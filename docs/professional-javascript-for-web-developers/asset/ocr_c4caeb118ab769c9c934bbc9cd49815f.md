Note that you must pass in an absolute URL to the `WebSocket` constructor. The same-origin policy does not apply to Web Sockets, so you can open a connection to any site. It is completely up to the server whether or not it will communicate with a page from a particular origin. (It can determine from where the request originated using information in the handshake.)

The browser attempts to create the connection as soon as the `WebSocket` object is instantiated. Similar to XHR, `WebSocket` has a `readyState` property that indicates the current state. The values, however, are different from those for XHR and are as follows:

+   - `WebSocket.OPENING (0)` — The connection is being established.
+   - `WebSocket.OPEN (1)` — The connection has been established.
+   - `WebSocket.CLOSING (2)` — The connection is beginning to close.
+   - `WebSocket.CLOSE (3)` — The connection is closed.

There is no `readystatechange` event for `WebSocket`; however, there are other events that correspond to the various states. The `readyState` always starts at 0.

You can close a Web Socket connection at any time using the `close()` method:

```
socket.close();
```

Upon calling `close()`, the `readyState` immediately changes to 2 (closing) and will transition to 3 when complete.

# Sending/Receiving Data

Once a Web Socket is open, you can both send data over and receive data from the connection. To send data to the server, use the `send()` method and pass in any string, for example:

```
var socket = new WebSocket('ws://www.example.com/server.php');
socket.send("Hello world!");
```

Since Web Sockets can only send plain text over the connection, you'll need to serialize more complex data structures before sending them over the connection. The following serializes data into a JSON string and then sends the string to the server:

```
var message = {
    time: new Date(),
    text: "Hello world!",
    clientId: "asdf89734rew"
};
socket.send(JSON.stringify(message));
```

The server would then need to parse the returned JSON to access the data.

When the server sends a message to the client, a `message` event is fired on the `WebSocket` object. The `message` event works similar to other messaging protocols, with the payload available through the `event.data` property: