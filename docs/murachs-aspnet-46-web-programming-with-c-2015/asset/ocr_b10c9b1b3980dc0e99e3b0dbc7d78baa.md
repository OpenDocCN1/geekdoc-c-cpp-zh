# How to choose a data source type

In chapter 4, you learned how to create a SqlDataSource control by dragging the control from the Toolbox to a form and then using the Configure Data Source command in its smart tag menu to start the Configure Data Source wizard. When you use this technique, the data source type is automatically set to Database.

You can also create a SQL data source using the Choose Data Source command in the smart tag menu of a bindable control. The exact technique for doing that varies depending on the control you're binding.

To create a SQL data source for a drop-down list, for example, you select the Choose Data Source command to start the Data Source Configuration Wizard. Then, you can choose New Data Source from the drop-down list in the first dialog box that's displayed and click OK. The technique for creating a SQL data source from a DataList control is similar. The only difference is that the Choose Data Source command in the control's smart tag menu includes a drop-down list that lets you select New Data Source.

Regardless of the bindable control you use, the Data Source Configuration Wizard dialog box shown in figure 13-2 is displayed. From this dialog box, you can select the Database icon and click OK. That drops the data source control onto the form next to the bindable control and brings you to the Configure Data Source dialog box.

# How to choose a data connection

The Configure Data Source dialog box, also shown in figure 13-2, lets you choose the data connection you want to use to connect to the database. From this dialog box, you can select a database file that's included in the App_Data folder of the project, or you can select an existing connection (one you've already created for this project or for another project). You can also click the New Connection button to display the Add Connection dialog box that's shown in the next figure.

To be sure you use the right connection, you can click the button with the plus sign on it to display the connection string. In this example, you can see that the connection string will attach the Halloween.mdf file at the specified location to the LocalDB engine. Here, DataDirectory refers to the project's App_Data folder.

Note that when you run an application that uses LocalDB, the database engine is started if it isn't already running, and the database is attached. In addition, the first time you try to connect to the LocalDB engine, an instance of the engine has to be created before it's started. Because of that, the connection may fail with a timeout message. If that happens, you should wait a few seconds while the creation finishes and then run the application again.