
- System: PostgreSQL
- Server: dbserver (or host.docker.internal or your PC's IP address)
- Username: quizuser
- Password: quizpass
- Database: quiz

If you'd rather use your preferred client application to access the database, enter localhost as the Server name. Popular options including Beekeeper Studio, DBeaver, and Postbird should be compatible.

## Docker Development Environment

Installing, configuring, and launching all seven applications (eight with Adminer) on a single server wouldn't leave much time for development! Fortunately, the whole environment can be managed with Docker so it starts in a few seconds and still supports live Node.js restarts using nodemon.

For this reason, Docker is the only software dependency you need to install. Even the Node.js runtime is managed by Docker.

A full Docker tutorial is beyond the scope of this book, but the web and ws directories have Dockerfile configurations (web.Dockerfile and ws.Dockerfile), which tell Docker how to build and run the Express and WebSocket applications from a lightweight Node.js 16 Alpine Linux base.

Both create a Docker image. You can think of it like a disk image containing all the files, libraries, and executables required to run an application.

You can start any number of Docker image instances. A running instance is known as a **container**. Think of it as an isolated Linux Virtual Machine that's running a single executable such as a database or Node.js application.

Launching a container requires a single docker run command. Fortunately, Docker Compose can manage and run all containers using a development environment configuration defined in docker-compose.yml. This does the following:

- Declares all containers, replicas, and restart policies.
- Defines all environment variables from the .env file.
- Attaches disk storage volumes so there's no need to re-initialize the database on every launch. It also mounts the libshared modules directory in both the web and ws projects.
- Overrides some Dockerfile settings to use nodemon and launch Node.js debugging servers.
- Connects all containers to the same internal Docker network.
- Configures the Traefik load balancer.

Start the whole environment in development mode from the project's root directory:

```
docker-compose up
```

The terminal shows a live activity log and any errors. nodemon restarts the web and ws applications whenever a JavaScript file is changed.

To gracefully shut down all applications, run the following command in another terminal from the project root:

```
docker-compose down
```

## Docker Production Environment

docker-compose-production.yml defines production-level settings, so the quiz application can be run on a live server. The configuration is simpler, because there's no need to override Dockerfile settings or launch Adminer.

Start the application in production mode with:

```
docker-compose -f ./docker-compose-production.yml up
```

## Is Docker Compose Suited to Production?

Probably not. It's not efficient to run PostgreSQL in a container, and there are better options such as Docker Swarm and Kubernetes to manage containers across multiple servers. But that's beyond the scope of this and most Docker books!

## Summary

Setting up a development environment is complex, but the choices you make at the start can affect the long-term success of your project. We're now in a good position to create a (mostly) stateless application, starting with the Express server in the next chapter.

## Chapter 15: Example Real-time Multiplayer Quiz: Express Code

The Express part of the quiz application:

- imports questions from the Open Trivia Database
- allows a player to create and start a new game with specific defaults
- allows other players to join that game

It serves all the client-side HTML, CSS, and JavaScript files. Eventually, users on the same game end up at the URL /game/<gameCode>/<playerName>, where the WebSocket server (see Chapter 16) takes over and controls the gameplay.

Docker starts two isolated HTTP servers and a single request could be directed to either by the Traefik load balancer. Even two requests from the same user on the same page—such as a CSS and JavaScript file—could be delivered by different servers. This is rarely an issue, because the web is stateless by default: the application avoids storing state on one server that wouldn't be available on the other.

Before we delve into the Express code, we'll take a look at the database code.

### Database Library

PostgreSQL database connectivity is handled by the Node.js pg library (see the documentation). This is loaded in the libshared/quizdb.js module, which provides a selection of functions to INSERT, UPDATE, SELECT, and DELETE records in the quiz database. The same module is used by both the web and ws servers.

The code initially imports the pg library and defines integer type parsers. By default, pg returns all record fields as strings, so a parser can convert it to the correct type:

```
import pg from 'pg';

// data type parsers
pg.types.setTypeParser(pg.types.builtins.INT2, v => parseInt(v, 10));
pg.types.setTypeParser(pg.types.builtins.INT4, v => parseInt(v, 10));
pg.types.setTypeParser(pg.types.builtins.INT8, v =>
parseFloat(v));
```

The code then defines a “connection pool” using the environment variable defaults:

```
const pool = new pg.Pool({
  host: process.env.POSTGRES_SERVER,
  port: process.env.POSTGRES_PORT,
  database: process.env.POSTGRES_DB,
  user: process.env.POSTGRES_QUIZUSER,
  password: process.env.POSTGRES_QUIZPASS
});
```

A pool provides a reusable set of database connection clients you can check out, use, release, and reuse. This has benefits including:

- There's no initial handshake delay when a client is reused.
- Each client is a separate connection to the database. Unlike a single connection, they can make simultaneous requests.

Here's a basic parameterized SQL query example that returns all records from the question table with an id between 1 and 10 using one of the pool connections:

```
// DB connection
const client = await pool.connect();

try {
  // fetch all questions with ids between 1 and 10
  const result = await client.query(
    'SELECT * FROM question WHERE id >= $1 AND id <= $2;',
    [1, 10]
  );
} catch(err) {
  console.log(err);
}
finally {
 // release client
 client.release();
}
```

The SQL SELECT string references $1 and $2, which are substituted with values in the first and second elements in the array. An array of row objects is returned when the query executes successfully.

Creating individual SQL commands can be cumbersome, and it's easy to miss or transpose array parameters. The libshared/quizdb.js module has private dbSelect(), dbInsert(), dbUpdate(), and dbDelete() functions, which make development easier. For example, the public playerCreate() function is used when adding a new player record for a specific game:

```
// create a new player
export async function playerCreate( game_id, name ) {
 return await dbInsert({
 table: 'player',
 values: { game_id, name },
 return: 'id'
 });
}
```

This calls the private dbInsert() function with a table name, a values object containing name/value pairs, and a return to fetch the id of the added record. The dbInsert() function returns the added id or false when an error occurs:

```
// database INSERT
// pass object: { table: <tablename>, values: <{ n1: v1,... }>,
return: <field> }
async function dbInsert(ins) {
 const
 ret = ins.return ? ` RETURNING ${ ins.return }` : '',
 key = Object.keys( ins.values ),
 sym = key.map( (v,i) => `$${i + 1}` ),
 sql = `INSERT INTO ${ ins.table } (${ key.join() }) VALUES(${ sym.join() }) ${ ret };`,
 client = ins.client || await pool.connect();
 let success = false;
 try {
   // run insert
   const i = await client.query(sql, Object.values( ins.values ));
   // successful?
   success = i.rowCount === 1;
   // return value?
   if (success && ins.return) {
     success = i.rows[0][ ins.return ];
   }
 } catch(err) {
 } finally {
   if (!ins.client) client.release();
 }
 return success;
}
```

The const values at the top are responsible for creating the SQL string:

```
INSERT INTO player (game_id, name) VALUES ($1, $2) RETURNING id;
```

There are four things to note here:

- key defines an array of property names extracted from the values object.
- sym defines an array of $1 to $N strings, which match the number of items in the key array.
- The property values from values are passed to the SQL query using Object.values( ins.values ).
- The calling function can pass its own pool.connect() object. This is necessary when it's running a series of updates in a database transaction.
