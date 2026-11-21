```
}
// send to all clients
if (type) this.#clientSend( type, data );
```

On receipt, each client executes the score() function in web/static/js/player.js to update the player totals. This regenerates the player table with the updated scores with the highest scoring player at the top:

```
// CLIENT-SIDE JAVASCRIPT
// update scores
export function score(pAll) {
init( pAll.sort((a, b) => b.score - a.score), true );
}
```

+   4. The server calls the Game object's #questionNext() method to fetch the next question. This is sent as a new questionactive message after another five seconds, and the process restarts.

The method returns undefined when the number of questions reaches the game.questions_asked. When this occurs, the server broadcasts a gameover message to all servers, which is handled by the #eventHandler() method in (ws/lib/game.js):

```
// incoming event sent to all game servers
async #eventHandler({ gameId, type, data }) {
console.log('Shared server event', type, data);
if (gameId !== this.gameId || !type) return;
// handle server event (on all servers)
switch (type) {
// game over
case 'gameover':
this.state.current = type;
data = {};
break;
}
// send to all clients
if (type) this.#clientSend( type, data );
```