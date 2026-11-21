
```javascript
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

```javascript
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

    if ( !this.id ) return null;

    // add player to game
    this.game.playerAdd( this );

    return this.id;
}
```

## Why Run a create() Method?

The Player class has a constructor function that runs when an instance of an object is created. Unfortunately, constructor functions can't be asynchronous, so it's necessary to run another method to handle initialization.

Player objects keep track of the user's ID, game ID, name, score, and the WebSocket connection is used by the send() method to send a message to an individual player:

```javascript
// send message to player
send( type = 'ws', data = {} ) {
  if ( this.#socket ) {
    this.#socket.send( `{ type }:${ JSON.stringify(data) }` );
  }
}
```

Player create() passes the gameId to a GameFactory() function defined in ws/lib/game.js:

```javascript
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
  console.log(`Game ${ gameId } added - active games on this server: ${ gameActive.size }`);

  return gameActive.get( gameId ) || null;
}
```

Game objects keep track of the game state and connected players. They're responsible for receiving a message from a single client, broadcasting that message to all WebSocket servers, and receiving the message back again, and sending it to all connected clients on the same game.

The GameFactory() function creates and returns a new Game object when the first player joins a specific game on each WebSocket server. This object is referenced in a gameActive JavaScript Map using the game ID integer as the reference. All subsequent players to join the same game on the same WebSocket server receive the same Game object.

Next, the joining client is sent a player message with an array of all existing player IDs and names (from the Game object's playerAll() method). When received, an init() function in the client-side web/static/js/player.js script adds each player to an HTML <table> and stores DOM references in a Map named player:

```javascript
// CLIENT-SIDE CODE
const
  pList = document.getElementById('player'),
  pNum = document.getElementById('pnum'),
  player = new Map();

// add new players
export function init(pAll, showScore = false) {
  clear(pList);
  player.clear();
  pAll.forEach(p => add(p, showScore));
}

// add a new player
export function add( p, showScore = false ) {
 if (!p.id || player.has(p.id)) return;

 const item = document.createElement('tr');
 (item.appendChild(document.createElement('th'))).textContent = p.name;
 const info = item.appendChild(document.createElement('td'));
 info.textContent = showScore ? p.score || 0 : 'joined';

 const pObj = {
 name: p.name,
 node: pList.appendChild(item)
 };
 pObj.info = pObj.node.getElementsByTagName('td')[0];

 player.set(p.id, pObj);
 pNum.textContent = player.size;
}
```

The player is now added to the player table in the database by calling the playerCreate() function in libshared/quizdb.js:

```javascript
// create a new player
export async function playerCreate( game_id, name ) {
 return await dbInsert({
 table: 'player',
 values: { game_id, name },
 return: 'id'
 });
}
```

Assuming the player can be inserted into the database, the Player object (this) is passed to the Game object's playerAdd() method:

```javascript
// add player to game
async playerAdd( player, broadcast = true ) {
 // add player to this server
 this.player.set( player.id, player );

 // broadcast event
 if (broadcast) {
   await db.broadcast(
       this.gameId,
       'playerAdd',
       { id: player.id, game_id: this.gameId, name: player.name }
   );
 }
}
```

This broadcasts a playerAdd message with the new player's ID, game ID, and name to all WebSocket servers. These send it to all connected clients on the same game (including the joining player). When received, the add() function in the client-side web/static/js/player.js script (shown above) adds the new player to the same HTML <table>.

## Starting a Game

After joining, any player can hit the START QUIZ button. This sends a start message to one WebSocket server, which broadcasts it to all servers and back to all clients. Each client calls a start() function in the client-side web/static/js/player.js script that shows which player started the game and initializes a five-second countdown timer using the startTimer() function in web/static/js/timer.js:

```javascript
// CLIENT-SIDE JAVASCRIPT
// started
export function start(pId) {
    if (!player.has(pId)) return;
    player.get(pId).info.textContent = 'started game';
    startTimer();
}
```

The Game object on the WebSocket server (ws/lib/game.js) receives the start message and calls the private #questionNext() method:

```javascript
// incoming client event
async clientMessage({ type, data }) {
  console.log('Data from client', type, data);
  // handle client event (on single server)
  switch (type) {
  case 'start':
    // fetch first question
    this.#state.current = type;
    // no question found?
    if (!await this.#questionNext( timerDefault )) {
      await db.broadcast( this.gameId, 'gameover' );
    }
    break;
  }
}
```

The #questionNext() method determines whether more questions can be asked, fetches the next question from the database, and broadcasts it using a questionactive message type to all WebSocket servers after a five-second delay:

```javascript
// fetch and broadcast next question
async #questionNext( delay ) {
// can ask next question?
if (this.#state.question >= this.cfg.questions_asked) return;
// fetch next question and answer set
const qSet = await db.questionFetch( this.#state.question +
this.#question_offset );
if (!qSet) return;
qSet.num = this.#state.question + 1;
this.#setTimer(async () => {
await db.broadcast( this.gameId, 'questionactive', qSet );
}, delay || 1);
return qSet.num;
}
```

The questionFetch() function defined in libshared/quizdb.js returns an object containing the question text and an array of answer objects where one has a correct property set to true:

```javascript
// fetch next question and answer set
export async function questionFetch( qNum ) {
    // fetch question
    const
    qCount = await questionCount(),
    question = await dbSelect('SELECT * FROM question ORDER BY id
    LIMIT 1
    OFFSET $1', [ qNum % qCount ]);

    if (question.length !== 1) return null;

    // fetch answers
    const answer = await dbSelect('SELECT * FROM answer WHERE
    question_id=$1 ORDER
    BY id;', [ question[0].id ]);

    if (!answer.length) return null;

    return {
        text: question[0].text,
        answer: answer.map( a => { return { text: a.text, correct:
        a.correct } })
    }
}
```

Note that the PostgreSQL OFFSET clause fetches the next question according to the random question_offset defined for the current game.

## Answering a Question

When each client receives the questionactive message it runs the show() function in the client-side web/static/js/question.js script to display the question and possible answer buttons:

```javascript
// CLIENT-SIDE JAVASCRIPT
// show question
export function show( q ) {
    currentQuestion = q;
    currentQuestion.answered = null;

    clear(question);
    clear(answers);
```
