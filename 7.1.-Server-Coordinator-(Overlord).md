## Introduction
Server Coordinator (or Overlord) is workers pairing and metadata exchanging happens. All workers and users will connect to the coordinator over WebSocket connections.
## Development
### Find best server for a user session
The main function to pick the most suitable server for a user is at [overlord/handlers.go](https://github.com/giongto35/cloud-game/blob/master/overlord/handlers.go#L213).
1) Overlord collects all available workers that don't serve game session.
2) Overlord sends addresses of those workers to clients.
3) On the Client side, it will test the latency from the list of addresses and sends back to overlord all latencies from that address list.
4) Overlord picks the most suiltable worker which is the one with smallest latency: