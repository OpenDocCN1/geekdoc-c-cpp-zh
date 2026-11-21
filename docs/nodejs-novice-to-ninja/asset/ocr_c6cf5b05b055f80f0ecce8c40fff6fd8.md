```
if ( !this.id ) return null;

// add player to game
this.game.playerAdd( this );

return this.id;
}
```

# Why Run a create() Method?

The Player class has a constructor function that runs when an instance of an object is created. Unfortunately, constructor functions can't be asynchronous, so it's necessary to run another method to handle initialization.

Player objects keep track of the user's ID, game ID, name, score, and the WebSocket connection is used by the send() method to send a message to an individual player:

```
// send message to player
send( type = 'ws', data = {} ) {
  if ( this.#socket ) {
    this.#socket.send( `{ type }:${ JSON.stringify(data) }` );
  }
}
```

Player create() passes the gameId to a GameFactory() function defined in ws/lib/game.js:

```
// active games
const gameActive = new Map();

// create and manage active game objects
export async function GameFactory( gameId ) {
  // game instance not exists?
  if ( !gameActive.has( gameId ) ) {
    // create new game instance
    const game = new Game();
    if ( await game.create( gameId ) ) {
      gameActive.set( gameId, game );
    }
  }
}
```