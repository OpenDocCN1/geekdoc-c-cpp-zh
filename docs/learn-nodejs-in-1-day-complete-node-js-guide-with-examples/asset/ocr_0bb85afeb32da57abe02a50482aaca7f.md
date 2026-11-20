# Code Explanation:

+   1. The first step is to include the mongoose module which is done through the require function. Once this module is in place, we can use the necessary functions available in this module to create connections to the database.

+   2. Next we specify our connect string to the database. In the connect string there are 3 key values which are passed.

+   - The first is 'mongodb' which specifies that we are connecting to a mongoDB database.
+   - The next is 'localhost' which means we are connecting to a database on the local machine.
+   - The next is 'EmployeeDB' which is the name of the database defined in our MongoDB database.

+   3. The next step is to actually connect to our database. The connect function takes in our URL and has the facility to specify a callback function. It will be called when the connection is opened to the database. This gives us the opportunity to know if the database connection was successful or not.

+   4. In the function, we are writing the string "Connection established" to the console to indicate that a successful connection was created.

+   5. Finally, we are closing the connection using the db.close statement.

If the above code is executed properly, the string "Connected" will be written to the console as shown below.

![](bbox=[0.11, 0.58, 0.9, 0.74])

+   3. Querying for data in a MongoDB database – Using the MongoDB driver we can also fetch data from the MongoDB database.

The below section will show how we can use the driver to fetch all of the documents from our Employee collection (This is the collection in our MongoDB database which contains all the employee related documents. Each document has an object id, Employee name and employee id to define the values of the document) in our EmployeeDB database.

```
var MongoClient = require('mongodb').MongoClient;
var url = 'mongodb://localhost/EmployeeDB';
```