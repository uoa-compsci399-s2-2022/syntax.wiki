# yjs

Yjs is a shared editing framework. It exposes Shared Types that can be manipulated like any other data type. But they are synced automatically

### y-webrtc
This is the provider used to connect users editing a note. Due to the serverless environment, A WebSocket connection will not work so a third-party connection handler will be needed if webrtc is undesirable. A room-name, ydoc and an optional password is required to create the connection. all users within the same room and ydoc, will be connected to each other over an encrypted peer connection.

### Y.Doc()
Y.Doc() is a shared CRDT strategy which handles all user updates.