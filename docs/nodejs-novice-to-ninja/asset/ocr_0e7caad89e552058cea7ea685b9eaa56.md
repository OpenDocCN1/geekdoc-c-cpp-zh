```
p.scoreQuestion = data.score;
this.#state.correctGiven = data.fastest;
this.#state.playersAnswered++;
}
// ...
}
// send to all clients
if ( type ) this.#clientSend( type, data );
// clean up completed game
if (this.#state.current === 'gameover') {
db.pubsub.off( 'event:${ this.gameId }`,
this.#handlerFunction);
await gameComplete( this.gameId );
}
}
```

A chain of events then commences on the WebSocket server that received the first answer response:

+   1. It broadcasts a questiontimeout to all servers and clients. When received, each client starts a timer of game.timeout_answered seconds, which indicates how long users have to respond (see web/static/js/main.js):

```
// CLIENT-SIDE JAVASCRIPT
// receive message
ws.addEventListener('message', e => {
const { type, data } = parseMessage( e.data );
if ( !type || !data ) return;
console.log( 'Data from server:', type, data );
switch ( type ) {
case 'questiontimeout':
startTimer( data.timeout );
break;
}
```