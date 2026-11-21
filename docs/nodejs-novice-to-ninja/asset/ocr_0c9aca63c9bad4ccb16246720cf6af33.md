Then click **select** next to the hits table.

# Sequelize ORM Functionality

The lib/pagehit.js file handles all Sequelize functionality. It loads the required modules and extracts the configuration parameters from the .env file using the dotenv module:

```
import dotenv from 'dotenv';
import Sequelize from 'sequelize';
import HttpReferrer from './httpreferrer.js';

// load .env configuration
dotenv.config();
```

(There's no need to import the mysql2 module, as sequelize loads it.)

The database name, user, and password connection parameters are passed to the Sequelize object constructor. A fourth options object defines the database type, host, and port:

```
// initialize ORM connection
const sequelize = new Sequelize(
process.env.MYSQL_DATABASE,
process.env.MYSQL_USER,
process.env.MYSQL_PASSWORD,
{
host: process.env.MYSQL_HOST,
port: process.env.MYSQL_PORT,
dialect: 'mysql'
}
);
```

Rather than defining a table, you create a JavaScript class from a Sequelize.Model class. The static init() method defines the property data types and indexes (note that each model has a default id, createdAt, and updatedAt date):

```
// define Hit class
class Hit extends Sequelize.Model {}
Hit.init(
{
```