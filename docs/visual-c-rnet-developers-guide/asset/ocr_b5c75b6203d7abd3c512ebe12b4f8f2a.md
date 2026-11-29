However, using ADO will help you to develop applications much faster. The following sections will help you understand both OLE-DB and ADO.

# Understanding OLE-DB

So, what is OLE-DB? As the name implies, it uses OLE (or more specifically, the component object model—COM) to provide a set of interfaces for data access. Just as with any other COM object, you can query, create, and destroy an OLE-DB object. The source of an OLE-DB object is a provider. The Visual C++ package provides a variety of OLE-DB providers, and more will likely arrive as vendors upgrade their database products. The nice thing about OLE-DB is that the same provider works with any Visual Studio product: Visual C++, Visual Basic, and C#.

OLE-DB also relies on events, just as any COM object would. These events tell you when an update of a table is required to show new entries made by other users or when the table you've requested is ready for viewing. You'll also see events used to signal various database errors and other activities that require polling right now.

Microsoft defines four major categories of OLE-DB user. It's important to understand how you fit into the grand scheme of things. The following list breaks the various groups down and tells how they contribute toward the use of OLE-DB as a whole.

+   - **Data provider** Someone who uses the OLE-DB SDK (software development kit) to create an OLE-DB provider. The provider uses interfaces to interact with the database and events to signal special occurrences.
+   - **Data consumer** An application, system driver, or user that requires access to the information contained in a database.
+   - **Data service provider** A developer who creates stand-alone utilities (services) that enhance the user's or administrator's ability to use or manage the contents of a database. For example, a developer could create a query engine that allows the user to make natural language requests for information in the database. A service works with the OLE-DB provider and becomes an integral part of it.
+   - **Business component developer** A developer who creates application modules or components that reduce the amount of coding required to create a database application. A component could be something as generic as a grid control that allows you to display a subset of the records in the database at a glance or something specific to the type of database being accessed.

Microsoft designed OLE-DB as an upgrade to ODBC. The fact is that many people still use ODBC because they perceive it as easier to use than OLE-DB or ADO. The pervasiveness of this view finally led Microsoft to create ODBC .NET for those developers who refuse to make the change. In addition, more database vendors provide ODBC access, although this is changing now. So, how does OLE-DB differ from ODBC? Table 7-1 shows the major differences between the two products. We'll discuss how these differences affect your usage decisions later in this chapter.

| Element | OLE-DB | ODBC | Description |
| :--- | :--- | :--- | :--- |
| Access type | Component | Direct | OLE-DB provides interfaces that interact with the data; user access to the data is through components designed to interact with OLE-DB. |
| Data access specialization | Any tabular data | SQL | Microsoft designed ODBC to use SQL as the basis for data transactions. In |