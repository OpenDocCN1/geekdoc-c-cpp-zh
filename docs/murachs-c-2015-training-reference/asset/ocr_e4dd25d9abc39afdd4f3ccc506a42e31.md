# How to choose the database model for a data source

The second step of the Data Source Configuration Wizard, shown at the top of figure 18-3, lets you choose the type of database model you want to use for the data source. The only option that’s currently available is Dataset. With this option, Visual Studio generates a dataset as shown in this chapter. Then, the data that’s retrieved from the database is stored in the dataset.

# How to choose the connection for a data source

The third step of the Data Source Configuration Wizard, also shown in figure 18-3, lets you choose the data connection you want to use to connect to the database. If you’ve previously defined a data connection, you can choose that connection from the drop-down list. To be sure you use the right connection, you can click the button with the plus sign on it to display the connection string.

In this example, the connection string will attach the MMABooks.mdf file at the specified location to the LocalDB engine. If you use a connection string like this, Visual Studio will display a dialog box when you click the Next button that asks if you want to include the file in your project. You may want to do that if the application is for a single user. That way, the database can easily be distributed with the application as described in chapter 26.

If you include the database file in your project, Visual Studio will modify the connection string so the AttachDbFilename value looks like this:

```
AttachDbFilename=|DataDirectory|\MMABooks.mdf
```

Here, DataDirectory refers to the output directory for the project. (The output directory is the directory where the executable file for the application is stored.)

By default, a database file that’s included in your project is copied to the output directory for the project every time the project is built. Then, when you run the application, the application works with the copy of the database file in the output directory. That means that any changes you make to the database aren’t applied to the database file in the project directory. And each time you rebuild the application, the database in the output directory is overwritten by the unchanged database in the project directory so you’re back to the original version of the database.

If you want to change the way this works, you can select the database file in the Solution Explorer and change its “Copy to Output Directory” property from “Copy always” to “Copy if newer.” Then, the database file in the output directory won’t be overwritten unless the database file in the project directory contains more current data.

Note that when you run an application that uses LocalDB, the database engine is started if it isn’t already running, and the database is attached. In addition, the first time you try to connect to the LocalDB engine, an instance of the engine has to be created before it’s started. Because of that, the connection may fail with a timeout message. If that happens, you should wait a few seconds while the creation finishes and then run the application again.