Docker automatically runs the `mysql/init.sql` script to initialize the database tables and indexes. You must run this manually before starting the Node.js application, either by running it in a MySQL client or using the terminal command:

```
mysql -h localhost -u pagehitus pagehitmysql < mysql/init.sql
```

(Change the host, user, or database names as necessary.)

In another terminal, install the Node.js `express`, `mysql2`, and `dotenv` dependencies referenced in `package.json`:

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

+   - the MySQL database at http://localhost:3306
+   - the Adminer database client at http://localhost:8080/
+   - the page hit service at http://localhost:8001/
+   - a test page web server at http://localhost:8888/

Different ports can be defined in the `.env` file if you have clashes.

Visit http://localhost:8888/page1.html or http://localhost:8888/page2.html to view page counters. Refresh and watch the counter increase.

You can examine the database data using the Adminer panels at http://localhost:8080/. Log on with the credentials specified in `.env`:

+   - System: **MySQL**
+   - Server: `host.docker.internal` (or your network IP address if not using Docker Desktop)