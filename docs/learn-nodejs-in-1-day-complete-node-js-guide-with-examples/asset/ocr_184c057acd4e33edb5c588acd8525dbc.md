![](bbox=[0.105, 0.015, 0.895, 0.365])

From the output,

It clearly shows that all of the employeeid's in the Employee collection were retrieved. This is because we use the MongoDB driver to connect to the database and retrieve all the Employee records and subsequently used "express" to display the records.

# Here is the code for your reference

```
```javascript
var express = require('express');
var app = express();
var MongoClient = require('mongodb').MongoClient;
var url = 'mongodb://localhost/EmployeeDB';
var str = "";
app.route('/Employeeeid').get(function(req, res)
{
    MongoClient.connect(url, function(err, db) {
    var cursor = db.collection('Employee').find();
    //noinspection JSDeprecatedSymbols
    cursor.each(function(err, item) {
        if (item != null) {
        str = str + " Employee id " + item.Employeeid + "";
        }
    });
    res.send(str);
    db.close();
    });
});
var server = app.listen(3000, function() {});
```
```