
- ORMs support multiple databases, which could be important if you’re distributing web software for others to install.

## The downsides of an ORM:

- They can still be difficult to learn. The [Sequelize manual](https://sequelize.org/master/manual/getting-started.html) is daunting, and that knowledge won’t be applicable elsewhere.

- An ORM won’t save you from poor data decisions.

- More complex queries can be difficult to express.

- ORMs are slower, and queries won’t necessarily be optimized.

- You’ll be unable to use advanced options provided in a specific database.

- Database-related bugs may be more difficult to debug.

An ORM can be ideal for prototypes and smaller projects. Native drivers with optimized, hand-crafted queries are better for larger projects where data requirements are more critical.

If I could offer one piece of advice: learn SQL.

Unlike most development technologies, SQL has persisted for half a century, and the skills are transferable to other databases. You’ll become more adept at modeling data and creating efficient applications that require less code. You’ll have fewer reasons to consider an ORM.

## Exercises

Adapt any of the page hit counter projects so different routes can return:

- Page hits during the past 24 hours.

- Page hits from the current IP address.

- Page hits from the same browser (Chrome, Edge, Safari, Firefox, etc.). This is tricky! Browser user agent strings purposely obfuscate the application! You may also need to parse and output another field to make searches more efficient.

## Summary

Databases are a core web application technology. If your database functions well, it won’t necessarily matter whether you write the business logic using Node.js, PHP, Python, Ruby, or .NET.

You need to start somewhere, so pick a database and create example projects. Choosing an SQL database with a native driver will have a steep learning curve, but persevere! It will make you a better web developer.

## SQL and NoSQL resources:

- Simply SQL
- “SQL vs NoSQL: The Differences”
- “SQL vs NoSQL: How to Choose”

## MongoDB resources:

- MongoDB website, documentation, downloads, and Docker image
- “An Introduction to MongoDB”
- mongo-express (Docker image), Mongoku (Docker image), and Robo 3T MongoDB clients
- mongodb and mongoose Node.js database drivers

## MySQL resources:

- MySQL website, documentation, downloads and Docker image
- “How to Install MySQL”
- Adminer (Docker image) and phpMyAdmin (Docker image) MySQL clients
- mysql, mysql2, and sequelize ORM Node.js database drivers
- “Using MySQL with Node.js and the mysql JavaScript Client”

You could also consider the MySQL-compatible MariaDB database system: documentation, downloads, Docker image, and mariadb Node.js module.

## PostgreSQL resources:

- PostgreSQL website, documentation, downloads, and Docker image
- Adminer (Docker image) and other PostgreSQL clients
- node-postgres, postgres, and Sequelize ORM Node.js database drivers

SQLite is a small, free, file-based SQL database engine. It’s not recommended for busy websites, but it can be ideal for demonstration projects, embedded systems, desktop, and mobile applications.

- SQLite website, documentation, and downloads
- better-sqlite3, sqlite3, sqlite, and Sequelize ORM Node.js database drivers

## Quiz

- 1. SQL is short for:
  - a. Simple Query Language
  - b. Structured Query Language
  - c. Statistical Query Language
  - d. Small & Quick Language

- 2. A MySQL database table can store:
  - a. table data
  - b. JSON data
  - c. XML data
  - d. all of the above

- 3. A MongoDB database can:
  - a. be used without a data schema
  - b. be used with a data schema
  - c. join data in two collections
  - d. all of the above

- 4. ORM is short for:
  - a. object-relational mapping
  - b. object-reference model
  - c. ordered-reference map
  - d. ordered-results management

- 5. A database index:
  - a. defines data in a specific order
  - b. is automatically used when required
  - c. should make queries faster
  - d. all of the above

## Chapter 11: Using WebSockets

This chapter demonstrates how to use **WebSockets**—a technology that makes it possible to open a two-way, interactive communication channel between a browser and a server. In the past, this was difficult to achieve on most platforms, and often required a third-party service. Node.js makes it easy, although we’ll delve into some deeper challenges.

> **Skip Ahead?**
> 
> It's possible to become a respected senior developer without touching WebSockets! You can skip this chapter, but the technology opens a world of opportunities you may not have considered before.

### What Are WebSockets?

The web is a request–response communication platform. Your browser requests a web page and receives HTML as the response from a web server. The page may reference assets such as images, fonts, CSS, and JavaScript; the browser makes an additional request for each.

![](img/d4731c5479f6bfd1ada49d65047b9e4c_204_0.png)

The browser initiates every request. A web server can’t arbitrarily push data to a user. It must be requested first.

Ajax techniques can be used to make web apps look as though they update in real time by initiating a polling request every few seconds. This can check for new data from a web server and update the DOM as necessary.

Few apps need go beyond this request–response model, because data changes infrequently in a typical web application. However, it’s not ideal for true real-time applications such as stock price dashboards, chat apps, and multiplayer games. Polling every second would be inefficient at certain times, and too slow at others. It’s also difficult for a server to determine what changed between two polling intervals: every browser could be asking for different data.

WebSockets provide a solution for real-time apps. The browser makes an initial WebSocket request, which opens a communication channel. At that point, either the browser or server can send a message that raises an event on the other device.

![](img/d4731c5479f6bfd1ada49d65047b9e4c_205_0.png)

Two things to be aware of:

- A browser can only send a message to the WebSocket server.
- The WebSocket server can send a message to any of its connected clients.

One browser can't directly message another. It can only send a message to the central WebSocket server and hope it gets forwarded as necessary.

### Example WebSocket Chat Application

The sections below explain how to create a simple real-time chat app using WebSockets. Chat apps are the “Hello, World!” of WebSocket demonstrations, so I apologize for being unoriginal—but they show the concepts without too much code.

To get started, navigate to the `wschat_code` directory in your terminal and install the Node.js dependencies with `npm install`.

Run the application with npm start.

Open http://localhost:3000/ in a number of browser tabs (you can also define your chat name on the query string—such as http://localhost:3000//Craig). Type something in one window, then press SEND or hit Enter, and you'll see it appear in every window.

![](img/d4731c5479f6bfd1ada49d65047b9e4c_206_0.png)

View the video to see the chat application in action.

### WebSocket Walkthrough

The application works by starting two server processes in the index.js file:

- An Express app with an EJS template to serve a single page with client-side HTML, CSS, and JavaScript. This runs at http://localhost:3000/ and uses the browser WebSocket API to send and receive messages.

- A WebSocket server, which listens for incoming client connections, receives messages, sends messages, and monitors disconnections. This runs at ws://localhost:3001/ and uses the Node.js ws library.
  - A "connection" event is raised when a connection is received from a browser. The handler function receives a socket object used to communicate with that individual device.
  - A socket "message" event is raised when a client sends a message. The chat application's handler function broadcasts that message to every connected client.
  - A socket "close" event is raised when the client disconnects (typically when the browser tab is closed or refreshed).

Here's the full server JavaScript code:

```
// WebSocket server
import WebSocket, { WebSocketServer } from 'ws';
const ws = new WebSocketServer({ port: cfg.wsPort });
// client connection
ws.on('connection', (socket, req) => {
console.log(`connection from ${ req.socket.remoteAddress }`);
// received message
socket.on('message', (msg, binary) => {
// broadcast to all clients
ws.clients.forEach(client => {
client.readyState === WebSocket.OPEN & client.send(msg, {
```
