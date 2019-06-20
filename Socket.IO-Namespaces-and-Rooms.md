**Namespaces**

Socket.IO allows you to “namespace” your sockets, which essentially means assigning different endpoints or paths.

**Custom namespaces**

To set up a custom namespace, you can call the of function on the server-side:

```
const nsp = io.of('/my-namespace');
nsp.on('connection', function(socket){
  console.log('someone connected');
});
nsp.emit('hi', 'everyone!');
```

On the client side, you tell Socket.IO client to connect to that namespace:

```
const socket = io('/my-namespace');
```

**Rooms**

Within each namespace, you can also define arbitrary channels that sockets can join and leave.

**Joining and leaving**

You can call join to subscribe the socket to a given channel:

```
io.on('connection', function(socket){
  socket.join('some room');
});
```

And then simply use to or in (they are the same) when broadcasting or emitting:

```
io.to('some room').emit('some event');
```