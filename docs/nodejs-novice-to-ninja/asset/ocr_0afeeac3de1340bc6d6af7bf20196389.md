```
// get game ID and player name
const
  slug = req.params.slug,
  gameId = libId.decode( slug ),
  game = gameId === null ? null : await gameFetch( gameId ),
  gameValid = game && gameId === game.id,
  playerName = libId.clean( req.params.name ) || 'Player';

if (gameValid && game.time_started === null) {
  // game open for players
  res.render('game', {
    domain: cfg.domain,
    wsDomain: cfg.wsDomain,
    slug,
    title: cfg.title,
    game,
    playerName
  });
}

else {
  // game has been started or is invalid
  // const url = `${cfg.domain }/game/${ slug }`;
  res.status(gameValid ? 403 : 404).render('error', {
    title: cfg.title,
    error: gameValid ? `You were too late to join the game at
${url} : The
game at ${url} is not valid. Did you enter it
correctly?`
  });
}
});
```

The function decodes the game code to an integer and fetches the game information from the database by calling gameFetch() in libshared/quizdb.js:

```
// fetch game data
export async function gameFetch( gameId ) {
  const game = await dbSelect('SELECT * FROM game WHERE id=$1;',
```