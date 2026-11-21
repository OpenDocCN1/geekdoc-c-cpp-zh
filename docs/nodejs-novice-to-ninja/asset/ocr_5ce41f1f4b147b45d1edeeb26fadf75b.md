```
// message received from client
socket.on('message', async (msg) => {
    // parse message
    msg = parseMessage(msg);

    // initialize player and game
    if (!player && msg.type === 'gameInit' && msg.data) {
        player = new Player();
        const pid = await player.create( msg.data.gameId,
        msg.data.playerName,
        socket );
        if (!pid) player = null;
    }
    else {
        // pass message to game object
        msg.data = msg.data || {};
        msg.data.playerId = player.id;
        await player.game.clientMessage( msg );
    }
});
```

A new Player object is created using the class defined in ws/lib/player.js. Its create( gameId, playerName, socket ) method is run:

```
// initialize new player
async create( gameId, playerName, socket ) {
    // player properties
    this.name = playerName;
    this.#socket = socket;

    // initialize game
    this.gameId = gameId;
    this.game = await GameFactory( gameId );
    if ( !this.game ) return null;

    // send existing players to new player
    this.send('player', this.game.playerAll())

    // create this player
    this.id = await db.playerCreate( this.gameId, playerName );
}
```