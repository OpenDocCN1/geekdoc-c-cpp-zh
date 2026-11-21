```
sendMessage('entered the chat room');
});
```

The sendMessage() function fetches the user's name and message from the HTML form, although the message can be overridden by any passed setMsg argument. The values are converted to a JSON object that's sent over the WebSocket channel using its ws.send() method:

```
// send message
function sendMessage(setMsg) {
    let
        name = dom.name.value.trim(),
        msg = setMsg || dom.message.value.trim();

    name && msg && ws.send( JSON.stringify({ name, msg }) );
}
```

The message is received by the server's "message" handler and broadcast to every connected client—including the client that sent the message. This triggers a "message" event on each client, with the event's data property set to the original JSON. The handler function parses this back to a JavaScript object and updates the chat window:

```
// receive message
ws.addEventListener('message', e => {
    try {
        const
            chat = JSON.parse(e.data),
            name = document.createElement('div'),
            msg = document.createElement('div');

        name.className = 'name';
        name.textContent = (chat.name || 'unknown');
        dom.chat.appendChild(name);

        msg.className = 'msg';
        msg.textContent = (chat.msg || 'said nothing');
        dom.chat.appendChild(msg).scrollIntoView({ behavior: 'smooth'
        });
    }
}
```