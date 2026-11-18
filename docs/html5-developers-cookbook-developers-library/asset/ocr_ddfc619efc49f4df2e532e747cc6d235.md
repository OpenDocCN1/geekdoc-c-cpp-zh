```
```javascript
// use send() to send the message
directorWebSocket.send(msg);
)
```
```

```
```javascript
// tell web socket to close
function closeWS() {
  console.log('disconnecting ws');
  updateStatus('disconnecting');
  // tell the web socket instance to close the connection
  directorWebSocket.close();
}
```
```

```
```javascript
// helper function to change the status of the web socket
function updateStatus(msg) {
  document.getElementById('wsState').innerHTML = msg;
}
```
```

```
```javascript
// add page load event listener to kick off init function
window.addEventListener('load', init, false);
```
```

```
```html
</script>
</head>
<body>
<div id="btnTryCall">
  <input type="text" id="msg" />
  <button id="btnSend">Send Message</button>
  <button id="btnClose">Close Web Socket</button>
</div>
<div id="wsState"></div>
<div id="messages"></div>
</body>
</html>
```
```

When the page loads from Listing 12.1, the init function is called. In the init function, the script adds the button event listeners and then creates a web socket connection by creating an instance of the WebSocket interface, passing in the address. After creating this instance, the recipe registers the onopen, onclose, onmessage, and onerror events, linking a function to each event. When the web socket successfully opens the connection, the onopen event is fired, and the onopen function called, changing the connection status displayed on the page. In this recipe, we have left in the console log statements so that in the developer log of your browser you can see the flow of the web socket connection.

The page displays an input box for the user to type a message and send through the web socket to the server. The message is sent in the postMessage function where you