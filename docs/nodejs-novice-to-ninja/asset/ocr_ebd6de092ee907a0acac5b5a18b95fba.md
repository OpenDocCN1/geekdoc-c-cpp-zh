In another terminal, install the Node.js express, mongodb, and dotenv dependencies referenced in package.json:

```
npm install
```

Then start the page hit application:

```
npm start
```

Finally, start a web server in another terminal so you can load test pages:

```
npx small-static-server 8888 ./test
```

You now have four services running:

+   • the MongoDB database at http://localhost:27017
+   • the Adminer database client at http://localhost:8080/
+   • the page hit service at http://localhost:8001/
+   • a test page web server at http://localhost:8888/

Different ports can be defined in the .env file if you have clashes.

Visit http://localhost:8888/page1.html or http://localhost:8888/page2.html to view page counters. Refresh and watch the counter increase.

You can examine the database data using the Adminer panels at http://localhost:8080/. Log on with the credentials specified in .env:

+   • System: MongoDB
+   • Server: host.docker.internal (or your network IP address if not using Docker Desktop)
+   • Username: root
+   • Password: rootuserpw
+   • Database: pagehitmongo