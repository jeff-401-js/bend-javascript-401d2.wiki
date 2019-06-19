**Wiki Definition:** Socket.IO is a JavaScript library for realtime web applications. It enables realtime, bi-directional communication between web clients and servers. It has two parts: a client-side library that runs in the browser, and a server-side library for Node.js. Both components have a nearly identical API. Like Node.js, it is event-driven.

Socket.IO primarily uses the WebSocket protocol with polling as a fallback option, while providing the same interface. Although it can be used as simply a wrapper for WebSocket, it provides many more features, including broadcasting to multiple sockets, storing data associated with each client, and asynchronous I/O.

It can be installed with the npm tool.

**Reading Definition:** Socket.IO is a JavaScript library for real-time web applications. It enables real-time, bi-directional communication between web clients and servers. It has two parts: a client-side library that runs in the browser, and a server-side library for node.js. Both components have an identical API.

**The client API provides us with following built in events −**

Connect − When the client successfully connects.

Connecting − When the client is in the process of connecting.

Disconnect − When the client is disconnected.

Connect_failed − When the connection to the server fails.

Error − An error event is sent from the server.

Message − When the server sends a message using the send function.

Reconnect − When reconnection to the server is successful.

Reconnecting − When the client is in the process of connecting.

Reconnect_failed − When the reconnection attempt fails.

**Key features of Socket.IO:**

It helps in broadcasting to multiple sockets at a time and handles the connection transparently.

It works on all platform, server or device ensuring the equality, reliability, and speed.

It automatically upgrades the requirement to WebSocket if needed.

It is a custom real-time transport protocol implementation on top of other protocols.

It requires both libraries to be used Client side as well as a server-side library.

IO works on work-based events. there are some reserved events which can be accessed using the Socket on server side like Connect, message, Disconnect, Ping and Reconnect.

There are some Client based reserved events like Connect, connect- error, connect-timeout and Reconnect etc.
