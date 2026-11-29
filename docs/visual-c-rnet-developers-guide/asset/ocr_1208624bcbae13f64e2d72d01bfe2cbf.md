ADO provides several advantages over previous database access methods. The following list will describe them for you.

+   - Independently created objects You no longer have to thread your way through a hierarchy of objects. This feature permits you to create only the objects you need, reducing memory requirements and enhancing application speed.
+   - Batch updating Instead of sending one change to the server, you can collect them in local memory and send all of them to the server at once. This feature results in improved application performance (because the update can be performed in the background) and reduced network load.
+   - Stored procedures These procedures reside on the server as part of the database manager. You'll use them to perform specific tasks on the dataset. ADO uses stored procedures with in/out parameters and a return value.
+   - Multiple cursor types Essentially, cursors point to the data you're currently working with. You can use both client side and server side cursors.
+   - Returned row limits You get only the amount of data you actually need to meet a user request.
+   - Multiple recordset objects Helps you to work with multiple recordsets returned by stored procedures or batch processing.
+   - Free threaded objects Enhances Web server performance.

There are two databinding models used for ActiveX controls. The first, simple databinding, allows an ActiveX control like a text box to display a single field of a single record. The second, complex databinding, allows an ActiveX control like a grid to display multiple fields and records at the same time. Complex databinding also requires the ActiveX control to manage which records and fields the control displays, something that the ADODC normally takes care of for simple databinding. Visual C++ comes with several ActiveX controls that support ADO, including these controls:

+   - DataGrid
+   - DataCombo
+   - DataList
+   - Hierarchical Flex Grid
+   - Date and Time Picker

Like OLE-DB, Microsoft-based ADO on COM. ADO provides a dual interface: a program ID of ADODB for local operations and a program ID of ADOR for remote operations. The ADO library itself is free threaded, even though the registry shows it as using the apartment threaded model. The thread safety of ADO depends on the OLE-DB provider that you use. In other words, if you're using Microsoft's ODBC OLE-DB provider you won't have any problems. If you're using a third party OLE-DB provider, you'll want to check the vendor documentation before assuming that ADO is thread safe (a requirement for using ADO over an Internet or intranet connection).

You'll use seven different objects to work with ADO. Table 7-2 lists these objects and describes how you'll use them. Most of these object types are replicated in the other technologies that Microsoft has introduced, although the level of ADO object functionality is much greater than that offered by previous technologies. We'll talk more about the ADO classes in the overview section of this chapter.

| Object | Class | Description |
| :--- | :--- | :--- |
| Command | CADOCommand | A command object performs a task using a connection or recordset object. Even though you can execute commands as part of the connection or recordset objects, the command object is much more flexible and allows you to |