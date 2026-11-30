+++
title = 'RemotePad 2.0: Drawing Over the Internet with a Relay on Cloudflare Workers'
date = 2026-11-29
tags = ['remotepad', 'c++', 'cloudflare', 'websocket', 'typescript', 'windows', 'linux']
image = "/images/remotepad/relay-architecture.svg"
description = "How RemotePad 2.0 reaches a tablet on another network: the PC and the tablet both connect out to a small relay on Cloudflare Workers, with one Durable Object for each room."
draft = false
+++

[RemotePad 1.1](/posts/2026/26_11_28_remotepad_1_1_a_windows_app/) works only on one local network: the tablet opens `http://<ip of the PC>:50005`. That is a problem when the tablet is in another room, behind another router, or on a mobile network. To fix it without port forwarding, I am building version 2. It is in beta (`2.0.0-beta`), and this post explains the design and how the relay works.

## The problem

The PC runs a small web server, and the tablet is the client. For a tablet on another network, one of three things must be true:

1. The router of the PC forwards a port to the PC. This needs access to the router, and it opens the PC to the Internet.
2. A VPN joins both devices. This needs software on the tablet.
3. Both sides connect **out** to a third computer that is on the Internet, and this computer passes the messages between them.

Outbound connections need no setup on a normal network, so I chose the third way. The third computer is a **relay**.

## The architecture

![Architecture of RemotePad 2: the PC and the tablets connect out to a relay on Cloudflare Workers; LAN mode stays direct.](/images/remotepad/relay-architecture.svg)

The LAN mode does not change. The host program still serves the page and the WebSocket on port 50005. The Internet mode adds a second path: the host opens one outbound `wss` connection to the relay, and each tablet opens its own `wss` connection to the same relay. The relay does not draw or capture anything. It only forwards messages between the host and the tablets of one room.

The relay is a [Cloudflare Workers](https://workers.cloudflare.com/) project, `remotepad-relay`, written in TypeScript. It has two parts:

- **A Worker** receives every request. It accepts only paths that start with `/r/<room>` (the page) or `/ws/<room>` (the WebSocket), and only when the room id has 16 to 64 characters from `A-Za-z0-9_-`. Anything else gets a 404.
- **A Durable Object, `Room`,** with SQLite storage. The Worker gives each room id to its own object (`idFromName`), so all the sockets of one room meet in one place, and rooms do not see each other.

I chose a Durable Object because a WebSocket message from the host must reach a socket that another connection opened. A plain Worker has no shared memory between requests. A Durable Object is a single instance for a name, and it keeps the list of sockets.

## How a session starts

Each session uses a new random **room id** and a new random **secret**. The PC shows the address of the tablet as a QR code (in the Windows application) or prints it (in the console version):

```
https://remotepad-relay.romheat.workers.dev/r/<room>#<secret>
```

The secret is after the `#`. A browser never sends that part to a server, so the page request carries only the room id. The page script reads the secret from `location.hash` and sends it in the first WebSocket message.

![The messages between the host, the relay and a tablet.](/images/remotepad/relay-messages.svg)

The steps in the diagram:

1. **The host connects** to `/ws/<room>?role=host` and sends `{"event":"auth","data":{"secret":"..."}}`. The first host to authenticate **sets the secret of the room**. The relay answers `auth_ok`.
2. **A tablet opens the page** from `/r/<room>`. The Worker serves the same web client that the LAN server embeds, so there is one client for both modes.
3. **The tablet connects** with `role=client` and sends the same `auth` message. A client can never set a secret: if the room has none yet, the client is refused. A wrong secret closes the socket with code 4401. The relay compares secrets as SHA-256 hashes with a constant-time function, so the time of the answer says nothing about the secret.
4. **The relay tells both sides.** The tablet gets `host_online` (or `host_offline` if the host is not there), and the host gets `client_joined` with the id that the relay gave to that tablet.
5. **The host sends `hello`** with its instance id. The tablet uses it, as on a LAN, to know if the server restarted or if only the network dropped for a moment.

## How messages travel

The relay has a short set of rules, and the host program does the rest:

- **Tablet to host.** The relay adds the field `"client": "<id>"` to each JSON message, so the host knows which tablet sent it.
- **Host to one tablet.** The host adds `"to": "<id>"`. The relay removes that field and sends the message to that socket only. If a **binary frame** follows, it goes to the same tablet. This is how a screen capture travels: first a JSON message that describes it, then the image as binary data.
- **Host to all tablets.** A message without `to` goes to every tablet. A clear-all-drawings command uses this.
- **Relay events.** `host_online` and `host_offline` go to the tablets. `client_joined` and `client_left` go to the host.
- **Ping.** The text `ping` gets `pong`. The Durable Object uses `setWebSocketAutoResponse`, so the answer does not wake the object, and a quiet room costs nothing.

If a second host connects to the same room, the relay closes the first one (code 4000, "replaced by a new host"). When the last host leaves, the tablets get `host_offline`, and the relay starts a timer of 10 minutes. If no host comes back, the object deletes the secret and the room. A host that reconnects within 10 minutes, for example after a Wi-Fi change, keeps the same room and the tablets continue.

## What changed in the host and in the page

The C++ side needed one change of design. Before, the message handler answered on a WebSocket of the LAN server. Now it answers on a `ClientChannel`, a small interface with `sendText` and `sendBinary`. The LAN server and the relay each implement it, so the code that handles strokes, undo, clear and captures does not know which transport a tablet uses. The relay client opens the outbound connection with [IXWebSocket](https://github.com/machinezone/IXWebSocket) and mbedTLS. It adds `to` to each answer and keeps one channel for each tablet that `client_joined` announced.

Two details were not obvious:

- **mbedTLS has no store of system certificates,** so `caFile=SYSTEM` fails. The program embeds a bundle of root certificates (the one from curl) in the binary. A test with an expired certificate is rejected, as it should be. The bundle must be refreshed from time to time.
- **The tablet sends fewer messages.** In relay mode the page groups the points of a stroke and sends them every 50 ms as one `drawmovebatch` message, and not one message for each pointer event. The Free plan of Cloudflare counts requests and WebSocket messages, and a fast pen sends many events.

The Windows application has a new **LAN / Internet** switch next to the port. LAN is the default. Internet uses the address in `RELAY_URL` if you set one, and otherwise the default relay. The console version uses the relay only when `RELAY_URL` is set. The settings can also come from `RELAY_ROOM` and `RELAY_SECRET`.

## How much of the Free plan does it use?

I tested the real application across two different networks, and it works well. The next question is whether the relay stays inside the Free plan of Cloudflare. These are the limits that matter (from the Cloudflare documentation, read on 30 November 2026):

| Limit (Free plan) | Value |
| --- | --- |
| Requests | 100,000 a day, reset at 00:00 UTC |
| Incoming WebSocket messages | counted 20 for 1 request; outgoing messages are free |
| Duration of a Durable Object | 13,000 GB-s a day, calculated at 128 MB |
| Idle object that can hibernate | no duration charge |
| SQLite storage | 5 million rows read and 100,000 rows written a day |
| Size of a received WebSocket message | 32 MiB |
| Static files | free and unlimited |

Two things in the design keep the numbers low. The tablet groups the points of a pen stroke every 50 ms, so a tablet that draws sends at most **20 messages a second**. And the Durable Object uses the hibernation API with an automatic `ping` answer, so a room with open but quiet sockets does not use duration.

**The estimates.** They are calculations from those limits and from the 20 messages a second of the code. They are not measurements from the relay. I assume that the host sends back as many messages as the tablet sends, which is a high figure.

| Case | Incoming messages | Requests that count | Share of 100,000 |
| --- | --- | --- | --- |
| A session of 1 hour, one tablet, 10 minutes of real drawing | 12,000 from the tablet, 12,000 from the host | about 1,200 | 1.2% |
| Drawing without a pause for 1 hour | 72,000 + 72,000 | 7,200 | 7.2% |
| Connections of one session (host and one tablet) | 2 sockets, 1 page | 3 | under 0.01% |
| The limit of the day, one tablet drawing all the time | 2,000,000 messages (40 a second, both directions, so 20 a second from each side) | 100,000 | about 14 hours of continuous drawing |

So one person can draw for most of a working day, and many short sessions fit in the same day. The two lines about duration and rows are not a risk:

- **Duration.** With hibernation, an idle room costs nothing. If hibernation did not work and every room counted as busy while it had open sockets, one hour of one room would cost 450 GB-s (0.125 GB for 3,600 s). The Free plan would then allow about 29 room-hours a day. This is the worst case, and it is still more than I use.
- **Rows.** A session writes a few rows: the secret, a timer when the host leaves, and the delete of the room. That is far from 100,000 a day.

A capture of the screen is one message of image data. Captures happen when the tablet asks for one (the refresh button, or a change of size), so they add little to the count, and they are far below the 32 MiB limit for a message.

When a free limit is exceeded, the operations of that kind fail until 00:00 UTC. For RemotePad this means that new connections fail until the next day. One thing in my design matters here: the route `/r/*` runs the Worker first, so each load of the page counts as a request too. That is one request for each tablet that joins, which is small.

What I do not know: the Cloudflare pages do not say if the requests of the Worker and the requests of the Durable Object use one pool of 100,000 or two. I assume one. They also do not say clearly if the automatic `ping` answer counts as an incoming message for the 20 to 1 ratio. It does not use duration, and a ping is rare, so the effect is small. I would like to check both with the dashboard of Cloudflare after a week of use, and I will update the post if the numbers differ.

## Limits and honest notes

- **The relay can see your drawings.** TLS protects the traffic on the way to the relay and back, but the relay passes the screen images and the strokes in clear form. For a private screen, deploy your own relay. The project is small: one Worker, one Durable Object and the static page.
- **A Free plan is shared by everyone who uses the same relay.** If other people use `remotepad-relay.romheat.workers.dev`, they use my 100,000 requests. For a team, deploy your own copy. The cost is zero on the Free plan.
- **It is a beta.** The relay has seven tests for its rules. I tested the application with a local `wrangler dev`, with a secure connection to the deployed relay and the embedded certificates, and now across two different networks.

The relay is deployed at `remotepad-relay.romheat.workers.dev`, and the 2.0.0-beta host takes it as the default for the Internet mode. The code of the host is in [github.com/csegura/remotepad](https://github.com/csegura/remotepad). If you try it from two networks, tell me what breaks.
