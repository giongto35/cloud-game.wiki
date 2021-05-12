# Room
Room is the core building block of Cloud Gaming stream in CloudRetro. Room Includes [Emulator](https://github.com/giongto35/cloud-game/blob/master/pkg/emulator/emulator.go) + [Encoder](https://github.com/giongto35/cloud-game/tree/master/pkg/encoder) + [WebRTC](https://github.com/giongto35/cloud-game/blob/master/pkg/webrtc/webrtc.go)
- [func NewRoom(roomID string, game games.GameMetadata, onlineStorage *storage.Client, cfg worker.Config)](https://github.com/giongto35/cloud-game/blob/master/pkg/worker/room/room.go#L121): Create a New Game Room: Initialize Game Emulator, Encoder, Video Stream Listener, Audio Stream Listener inside.
   - [for input := range peerconnection.InputChannel](https://github.com/giongto35/cloud-game/blob/master/pkg/worker/room/room.go#L270): Listen from PeerConnection Input Channel and pass input to WebRTC Input Data Channel.
   - [webRTC.ImageChannel <- webrtc.WebFrame{Data: data.Data, Timestamp: data.Timestamp}](https://github.com/giongto35/cloud-game/blob/master/pkg/worker/room/media.go#L120 ) : Pass image from emulator to WebRTC Video stream
   - [webRTC.AudioChannel <- audio](https://github.com/giongto35/cloud-game/blob/master/pkg/worker/room/media.go#L66) : Pass audio from emulator to WebRTC Audio Stream

# Worker a.k.a Streaming Server
Worker runs multiple gaming sessions inside a worker. User communicates with Worker directly over P2P connection.
- [func NewHandler(cfg worker.Config, wrk *Worker) *Handler](https://github.com/giongto35/cloud-game/blob/master/pkg/worker/handlers.go#L40) : Worker Handler includes Rooms, [Cloud Storage](https://github.com/giongto35/cloud-game/blob/master/pkg/worker/cloud-storage/storage.go), User Sessions, and connection with Coordinator.

# Worker Pairing
User firstly connects to Coordinator. Coordinator first finds the best worker to user and setup WebRTC connection between user and worker. After WebRTC connection is setup, Coordinator is no longer involved.
- [func (o *Server) getBestWorkerClient(client *BrowserClient, zone string) (*WorkerClient, error)](https://github.com/giongto35/cloud-game/blob/master/pkg/coordinator/handlers.go#L245) : get Best Worker Client for new user
- [bc.Send(cws.WSPacket{ID:   "init", Data: createInitPackage(}, nil)](https://github.com/giongto35/cloud-game/blob/master/pkg/coordinator/handlers.go#L232) : First init message that trigger peer to peer connection setup
- [func (o *Server) useragentRoutes(bc *BrowserClient)](https://github.com/giongto35/cloud-game/blob/master/pkg/coordinator/routes.go#L19) : User's Routing to setup Peer to Peer Connection
   - [https://github.com/giongto35/cloud-game/blob/master/docs/STREAMING.md](https://github.com/giongto35/cloud-game/blob/master/docs/STREAMING.md) : Detailed flow of WebRTC connection setup