

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_222_0.png)

Any attempt to move the cell pointer will result in an error message. In addition, when you close the database, you'll receive another error message. Finally, in some situations, the problem is severe enough to cause damage to your database. Following is the message that you'll see when the application attempts to write a NULL value to the database.

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_222_1.png)

Don't try to debug the application at this point, unless you're working with scrap data you don't care about losing. Generally, the application won't work no matter how much effort you put into it. The underlying problem is that Microsoft has changed certain data types and didn't design the older controls to work with these new data types.

The only grid at your disposal is the DBGrid Control. Unfortunately, Microsoft designed this control to work with Visual Basic, and using it within Visual C++ is difficult, to say the least (it is possible with a lot of coding). The end result is that you can't create a pure unmanaged database application in Visual C++ that uses a grid view without a lot of effort. Hopefully, Microsoft will receive enough requests to warrant fixing this hideous problem, but in the meantime, your best option for complex unmanaged database applications that require a grid view is to keep them in Visual Studio 6.0.

## Writing an OLE-DB Application

OLE-DB is one of the latest in a long string of database technologies that Microsoft introduced over the years. For Visual C++ developers, OLE-DB is the latest product to use for unmanaged applications. We discussed the theory behind this technology in Chapter 7: Chapter 9 will show you how to create managed code using ODBC .NET and ADO.NET. This chapter shows you how to create an unmanaged application using OLE-DB that includes a form view and printing. As mentioned in the "Working with Grids" section, you'll experience significant problems working with grids in an unmanaged environment in Visual Studio .NET.

We'll also discuss some of the issues regarding OLE-DB in this chapter. For example, unlike ODBC, you don't use the DDX_FieldXX functions to provide data exchange between the controls on the form and your database—we'll use the DXX_Xxx functions to move data between the database and controls instead. These differences between ODBC, DAO (Data Access Objects), and OLE-DB are important if you plan to move from one technology to another in order to improve the flexibility or performance of your applications.

## Browser Alert

You may find that you want some additional training once you get done reading this chapter. There are a lot of places on the Internet that provide training for using Visual C++ with OLE-DB, OLE-DB, DAO, and ODBC. For example, you'll find that Universal Software Solutions at http://www.unisoftinc.com/courses/ provides in-depth courses on using Visual C++, relational databases, and newer Microsoft object technologies like DCOM and COM+. Another open source is DevelopMentor at http://www.develop.com/. DevelopMentor offers a variety of courses on both object technology and Visual C++ (including various forms of database access). This company used to offer some DAO-specific classes but have since dropped them.

## Creating the OLE-DB Project

This section of the chapter shows how to create the OLE-DB Project shell. Setting up a database application is only slightly more complex than creating other application types. However, you do need to perform a few special tasks to get a good start on your application. The following steps show you how.

- 1. Create a new MFC application named OLE-DB. You'll see the MFC Application Wizard dialog.
- 2. Select the Application Type tab. Choose the Single Document option.
- 3. Select the Database Support tab. You'll see a dialog box similar to the one shown here (the screenshot shows the Database View Without File Support option selected—normally the tab has the None option selected).

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_223_0.png)

- 4. Choose Database View Without File Support from the list of options. Now we need to choose a data source for our application. Remember that OLE-DB uses a provider in place of the mechanism used by ODBC; therefore, we have no need for a DSN.
- 5. Click Data Source. You'll see the Provider tab of the Data Link Properties dialog. We'll use this dialog to choose the data source and determine how we'll access it. Since we're using an Access database for this example, we'll work with the Microsoft Jet 4.0 OLE DB Provider (working with the other OLE-DB providers is about the same). You'll go through the same steps listed here, but the entries that you'll be required to make on the various tabs will vary by provider. For example, SQL Server will require you to enter a server name along with other connection criteria, like the type of security that you prefer to use when accessing the server. The Microsoft Jet 4.0 OLE DB Provider requires the least information for gaining access to the database.
- 6. Choose the Microsoft Jet 4.0 OLE DB Provider option, then click Next. You'll see the Connection tab of the Data Link Properties. This tab is where you specify the location of the database you want to access, along with a username and password.
- 7. Type the full path to the database, which is **[Chapter 08\Data\Food.MDB]** in the example. (You can also use the Browse button to locate the database on your hard drive.)
- 8. Type a username and password in the appropriate fields. Neither value should be required for the example database.
- 9. Click the Test Connection button. You should see a Test Connection Succeeded dialog if you entered the information into the Connection tab properly. If you don't see the dialog, make sure you have all of the right values. More often than not, the problem is a mistyped password (something that's easy to do because Visual C++ replaces the password with asterisks).
- 10. Click OK. You now have a connection to the database that doesn't rely on a DSN.
- 11. Click OK to close the Database Options dialog. You should see a Select Database Object dialog like the one shown here. As you can see, you can choose from Views, Tables, or System Tables. (Note that this is an improvement from the previous version of Visual C++, in which the dialog contained only table names.)

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_224_0.png)

- 12. Highlight the FoodOrders view. You could have also selected a table. However, you'll normally use a query to access the contents of a database so that you can get just the data you want and in the order you want it. Click OK.
- 13. Select the Generated Classes tab. You'll see a dialog similar to the one shown next. There isn't anything to change on this dialog, but it's important to verify that the wizard has chosen COleDBRecordView in the Base Class field. This class will provide you with the functionality needed to make viewing your database easier.

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_225_0.png)

- 14. Click Finish. Visual C++ will create the new project for you.

### Designing the Form View

It's important to remember that the document/view architecture of Visual C++ consists of two elements. The document is the data that you want to display, while the view is the presentation of that data. Consequently, you can create multiple views for a single document. In many cases, database management programs rely on this behavior to present the user with both an overview and the details of a database. With multiple views, each view can concentrate on a particular display feature. The form view of a database application contains the details of a single database record. It enables the user to view the details of a record without resorting to odd display manipulations. Complex database applications will often nest form views, with each view presenting more detail than the last.

Figure 8-1 shows the form used for this example. The IDD_OLE_DB_FORM contains fields for a single customer entry in a fictional database (FOOD.MDB). This database consists of two tables: Foods and Orders. The Food_ID field links the two tables. The example relies on a composite view of the two tables called FoodOrders. You can see all of these details by looking at the database on the source code CD.

