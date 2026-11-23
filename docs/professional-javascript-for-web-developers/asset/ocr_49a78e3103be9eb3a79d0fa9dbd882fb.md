+   - IDBDatabaseException.TIMEOUT_ERR (10) — The operation could not be completed in the amount of time available.
+   - IDBDatabaseException.QUOTA_ERR (11) — Not enough remaining disk space.

By default, a database has no version associated with it, so it’s a good idea to set the initial version when starting out. To do so, call the setVersion() method and pass in the version as a string. Once again, this creates a request object on which you’ll need to assign event handlers:

```
if (database.version != "1.0") {
    request = database.setVersion("1.0");
    request.onerror = function(event) {
        alert("Something bad happened while trying to set version: " +
        event.target.errorCode);
    };
    request.onsuccess = function(event) {
        alert("Database initialization complete. Database name: " + database.name +
        ", Version: " + database.version);
    };
} else {
    alert("Database already initialized. Database name: " + database.name +
    ", Version: " + database.version);
}
```

IndexedDBExample01.htm

This example tries to set the version of the database to “1.0”. The first line checks the version property to see if the database version has already been set. If not, then setVersion() is called to create the version change request. If that request is successful, then a message is displayed indicating that the version change is complete. (In a real implementation, this is where you would set your object stores. See the next section for details.)

If the database version is already “1.0”, then a message is displayed stating that the database has already been initialized. This basic pattern is how you can tell if the database you want to use has already been set up with appropriate object stores or not. Over the course of a web application, you may have many different versions of the database as you update and modify the data structures.

# Object Stores

Once you have established a connection to the database, the next step is to interact with object stores. If the database version doesn’t match the one you expect then you likely will need to create an object store. Before creating an object store, however, it’s important to think about the type of data you want to store.

Suppose that you’d like to store user records containing username, password, and so on. The object to hold a single record may look like this:

```
var user = {
    username: "007",
    firstname: "James",
    lastname: "Bond",
    password: "foo"
};
```