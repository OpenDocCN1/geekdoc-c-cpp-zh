
## Node.js and NoSQL Databases

Over the years, NoSQL databases such as MongoDB and MySQL have become quite popular as databases for storing data. The ability of these databases to store any sort of content and particularly in any sort of format is what makes these databases so famous.

Node.js has the ability to work with both MySQL and MongoDB as databases. In order to use either of these databases, you need to download and use the required modules using the Node package manager.

For MySQL, the required module is called "mysql" and for using MongoDB the required module to be installed is "Mongoose."

With these modules, you can perform the following operations in Node.js

- 1. Manage the connection pooling – Here is where you can specify the number of MySQL database connections that should be maintained and saved by Node.js.
- 2. Create and close a connection to a database. In either case, you can provide a callback function which can be called whenever the "create" and "close" connection methods are executed.
- 3. Queries can be executed to get data from respective databases to retrieve data.
- 4. Data manipulation such as inserting data, deleting and updating data can also be achieved with these modules.

For the remaining topics, we will look at how we can work with MongoDB databases within Node.js.

## Using MongoDB and Node.js

As discussed in the earlier topic, MongoDB is one of the most popular databases used along with Node.js.

During this chapter, we will see

- How we can establish connections with a MongoDB database
- How we can perform the normal operations of reading data from a database as well as inserting, deleting and updating records in a mongoDB database.

For the purpose of this chapter, let's assume that we have the below mongoDB data in place.

Database name: EmployeeDB

Collection name: Employee

```
Documents
{
  {Employeeid: 1, Employee Name: Guru99},
  {Employeeid: 2, Employee Name: Joe},
  {Employeeid: 3, Employee Name: Martin},
}
```

- 1. **Installing the NPM Modules** To access Mongo from within a Node application, a driver is required. There are number of Mongo drivers available, but MongoDB is among the most popular. To install the MongoDB module, run the below command `npm install mongodb`

- 2. **Creating and closing a connection to a MongoDB database.** The below code snippet shows how to create and close a connection to a MongoDB database.

```
var MongoClient = require('mongodb').MongoClient;
var url = 'mongodb://localhost/EmployeeDB';
MongoClient.connect(url, function(err, db) {
	console.log("connected");
	db.close();
});
```

### Code Explanation:

- 1. The first step is to include the mongoose module which is done through the require function. Once this module is in place, we can use the necessary functions available in this module to create connections to the database.

- 2. Next we specify our connect string to the database. In the connect string there are 3 key values which are passed.

  - The first is 'mongodb' which specifies that we are connecting to a mongoDB database.
  - The next is 'localhost' which means we are connecting to a database on the local machine.
  - The next is 'EmployeeDB' which is the name of the database defined in our MongoDB database.

- 3. The next step is to actually connect to our database. The connect function takes in our URL and has the facility to specify a callback function. It will be called when the connection is opened to the database. This gives us the opportunity to know if the database connection was successful or not.

- 4. In the function, we are writing the string "Connection established" to the console to indicate that a successful connection was created.

- 5. Finally, we are closing the connection using the db.close statement.

If the above code is executed properly, the string "Connected" will be written to the console as shown below.

![](img/cbcb6538723209554d9dc578069d9e55_55_0.png)

- 3. Querying for data in a MongoDB database – Using the MongoDB driver we can also fetch data from the MongoDB database.

The below section will show how we can use the driver to fetch all of the documents from our Employee collection (This is the collection in our MongoDB database which contains all the employee related documents. Each document has an object id, Employee name and employee id to define the values of the document) in our EmployeeDB database.

```
var MongoClient = require('mongodb').MongoClient;
var url = 'mongodb://localhost/EmployeeDB';
MongoClient.connect(url, function(err, db) {
    var cursor = db.collection('Employee').find();
    cursor.each(function(err, doc) {
        console.log(doc);
    });
});
```

### Code Explanation:

- 1. In the first step, we are creating a cursor (A cursor is a pointer which is used to point to the various records fetched from a database. The cursor is then used to iterate through the different records in the database. Here we are defining a variable name called cursor which will be used to store the pointer to the records fetched from the database. ) which points to the records which are fetched from the MongoDb collection. We also have the facility of specifying the collection 'Employee' from which to fetch the records. The find() function is used to specify that we want to retrieve all of the documents from the MongoDB collection.

- 2. We are now iterating through our cursor and for each document in the cursor we are going to execute a function.

- 3. Our function is simply going to print the contents of each document to the console.

Note: It is also possible to fetch a particular record from a database. This can be done by specifying the search condition in the find() function. For example, suppose if you just wanted to fetch the record which has the employee name as Guru99 then this statement can be written as follows "var cursor=db.collection('Employee').find()."

If the above code is executed successfully, the following output will be displayed in your console.

### Output:

![](img/cbcb6538723209554d9dc578069d9e55_56_0.png)

From the output,

You will be able to clearly see that all the documents from the collection are retrieved. This is possible by using the find() method of the mongoDB connection (db) and iterating through all of the documents using the cursor.

- 4. Inserting documents in a collection – Documents can be inserted into a collection using the insertOne method provided by the MongoDB library. The below code snippet shows how we can insert a document into a mongoDB collection.

```
var MongoClient = require('mongodb').MongoClient;
var url = 'mongodb://localhost/EmployeeDB';
MongoClient.connect(url, function(err, db) {
  db.collection('Employee').insertOne({
    Employeeid: 4,
    EmployeeName: "NewEmployee"
  });
});
```

### Code Explanation:

- 1. Here we are using the insertOne method from the MongoDB library to insert a document into the Employee collection.
- 2. We are specifying the document details of what needs to be inserted into the Employee collection.

If you now check the contents of your MongoDB database, you will find the record with Employeeid of 4 and EmployeeName of "NewEmployee" inserted into the Employee collection.

Note: The console will not show any output because the record is being inserted in the database and no output can be shown here.

To check that the data has been properly inserted in the database, you need to execute the following commands in MongoDB

- 1. Use EmployeeDB
- 2. db.Employee.find({Employeeid :4 })

The first statement ensures that you are connected to the EmployeeDb database. The second statement searches for the record which has the employee id of 4.

### 5. Updating documents in a collection

Documents can be updated in a collection using the updateOne method provided by the MongoDB library. The below code snippet shows how to update a document in a mongoDB collection.

```
var MongoClient = require('mongodb').MongoClient;
var url = 'mongodb://localhost/EmployeeDB';
MongoClient.connect(url, function(err, db) {
  db.collection('Employee').updateOne({
    "EmployeeName": "NewEmployee"
  }, {
    $set: {
      "EmployeeName": "Mohan"
    }
  });
});
```

### Code Explanation:

- 1. Here we are using the "updateOne" method from the MongoDB library, which is used to update a document in a mongoDB collection.
- 2. We are specifying the search criteria of which document needs to be updated. In our case, we want to find the document which has the EmployeeName of "NewEmployee."
- 3. We then want to set the value of the EmployeeName of the document from "NewEmployee" to "Mohan".

If you now check the contents of your MongoDB database, you will find the record with Employeeid of 4 and EmployeeName of "Mohan" updated in the Employee collection.

To check that the data has been properly updated in the database, you need to execute the following commands in MongoDB

- 1. Use EmployeeDB
- 2. db.Employee.find({Employeeid :4 })

The first statement ensures that you are connected to the EmployeeDb database. The second statement searches for the record which has the employee id of 4.

### 6. Deleting documents in a collection

Documents can be deleted in a collection using the "deleteOne" method provided by the MongoDB library. The below code snippet shows how to delete a document in a mongoDB collection.

```
var MongoClient = require('mongodb').MongoClient;
var url = 'mongodb://localhost/EmployeeDB';
```
