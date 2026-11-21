
![](img/2f7f6d57daf7bad0a388e880ce82d059_378_0.png)

## Address Book Application Version 1.0

### Test Cases Document

- Document History ........................ 2
- Outstanding Issues ...................... 2
- Test Plans .............................. 2
- Add new Address with Name as nothing .... 2
- Add new Address with Address as nothing . 3
- Update Address .......................... 3
- Cancel Address .......................... 3
- Delete existing Address data ............ 4

Figure 19.28 : Test case document snapshot

When you run the application you can get the following error. This happens because the connection string is not pointing to proper path where MDB file exists.

![](img/2f7f6d57daf7bad0a388e880ce82d059_378_1.png)

Figure 19.29 : Error while running address book application

So click on the config file “WindowsAddressBook.exe.config” which is present in the “Debug” folder and open the same in notepad.

![](img/2f7f6d57daf7bad0a388e880ce82d059_379_0.png)

Figure 19.30 : Edit “WindowsAddressBook.exe.config”

After you edit the config file in notepad change the “DataSource” property in “ConnectionString” to the path where the database file .MDB is located.

## 20 Test Yourself

### Q1. “Crushader” company wants to revamp his website. One of the important changes “Crushader” want is to display Ad banners. As a developer you want to initialize the banner image paths when the first user accesses the application. So what will you do?

- 1. Add code in application_onstart event of global.asax file.
- 2. Add code in application_begin_request event of global.asax file.
- 3. Add code to session_onstart event of global.asax.
- 4. Add code in page_load event handler in the startup page of the application.
- 5. Create a user control named “Banner.ascx” and initialize all the image paths in this ascx. Then include this banner.ascx in all the pages of the application which needs the banner displays.

Answer 1.

### Q2. Which one of the following is a limitation of XML serialization?

- A. In classes that implement IEnumerable, the collection is not serialized.
- B. You cannot serialize an object's public fields.
- C. You cannot serialize DataSet objects.
- D. You cannot serialize XmlNode object.
- E. It does not serialize type information.

Answer E

XML serialization does not include type information. For example, if you have a Customer object that exists in the Library namespace, there is no guarantee that it will be deserialized into an object of the same type.

### Q3. Which one of the following occurs when a struct type is cast to an interface that it implements?

- A. The original value type variable is destroyed.
- B. A trappable InvalidCastException runtime error occurs.
- C. A compiler error occurs; struct types cannot implement an interface.
- D. The struct type is boxed and a new reference type created.
- E. The original value type is cloned using the ValueType class' implementation of ICloneable.

D. But yes you can implement interface in structures. As interface can be only reference types so it will boxed.

```
internal class Piston {}
internal class Engine
{
    private Piston[] myPistons = new Piston[4];
    public bool Ignition()
    {
        //some code
    }
}
public class Car
{
    private Engine myEngine = new Engine();
    public void Start()
    {
        //put in keys etc..
        if (myEngine.Ignition())
        {
            //some more code
        }
    }
}
```

What concept does the above sample code demonstrate?

- A. Delegation
- B. Composition
- C. Polymorphism
- D. Combination
- E. Inheritance

Answer B

As a developer you are displaying product data from SQL Server. Product table has Productid and ProductName. You write ADO.NET code that uses a SqlDataAdapter object and a SqlCommand object to retrieve the product data from the database by calling a stored procedure. You set the CommandType property of the SqlCommand object to CommandType.StoredProcedure. You set the CommandText property of the object to procProductList. Your code successfully fills a DataTable object with a list of products that is sorted by ProductID in descending order. You want the data to be displayed in reverse alphabetic order by ProductName. What should you do?

- A. Set the command text to "SELECT * FROM procProductList ORDER BY ProductName DESC;" then bind the DataGrid control to the DataTable object.
- B. Create a new DataView object based on the DataTable object.
- C. Set the Sort Property of the DataView object to "ProductName DESC".
- D. Bind the DataGrid control to the DataView object.
- E. Set the AllowSorting property of the DataGrid control to True.
- F. Set the SortExpression property of the DataGridColumn that displays ProductName to bind the DataGrid control to the DataTable object.
- G. Set the DisplayExpression property of the DataTable object to "ORDER BY ProductName DESC". Bind the DataGrid control to the DataTable object.

Answer A

### Q6. What is the fastest way to concat strings in ASP.NET ? What should you do?

- A. Write code that uses the Append method of the StringBuilder object.
- B. Write code that uses the Substring method of the String object.
- C. Write code that uses the Concat method of the String object.
- D. Write code that uses the plus-sign (+) operator to concatenate the strings.

Answer : A

### Q7. "Virtual Software public limited" wants to connect to SQL Server 6.5 using ASP.NET ?

- A. Use a SqlConnection object to connect to the database, and use a SqlCommand object to run a stored procedure that returns the data.
- B. Use an OleDbConnection object to connect to the database, and use an OleDbCommand object to run a stored procedure that returns the data.
- C. Configure SQL Server to support HTTP access, and create an XML template to run a stored procedure that returns the data in XML format.
- D. Use COM interop to create an ADODB.Connection object, and use an ADODB.Command object to run a SQL statement that returns the data.

Answer : B

You can not use SQL Server .NET Data Provider for SQL Server 6.5. Its only for SQL 7.0 and later

### Q8. You want to only get changed data in a dataset which of the below is the best way ?

- A. productInfo.GetChanges(DataRowState.Detached);
- B. productChanges = productInfo.GetChanges(0);
- C. productChanges.Merge(productInfo, true);
- D. productChanges.Merge(productInfo, false);

Answer : B

### Q9. Which of the following does the actual .NET code execute ?

- A. MSIL       B. CLS
- C. CLR        D. C#
- E. CTS

Ans : C

### Q10. Hiding implementation and exposing the interface in OOP's is called as :

- A. Polymorphism
- B. Encapsulation
- C. Overloading
- D. Static

Ans : B

### Q11. Garbage collector runs ?

- 1. When Application is running for more than 30 minutes.
- 2. Every 1/4th Millisecond.
- 3. When application is running low of memory.
- 4. Its very random and takes random time from the CPU clock.

Ans : 3

### Q12. Which line is invalid in the code below ?

```
1. interface Test2
2. {
3. . . int i;
4. void Method2A(int);
5. string Method2B ();
6. }
```

- A. Line 3
- B. Line 4
- C. Line 5

Answer : A

### Q13. You want to debug a Web-based ASP.NET application. But for some cause debugging information is not shown. What could be missing?

- A. <%@ Page Debug="true" %>
- B. <%@ Application Debug="true" %>
- C. <%@ Page Trace="true" %>
- D. <%@ Application Trace="true" %>

Answer : A.

### Q14. What property is used on the DataTable to indicate conflicts after update method is called?

- A. HasErrorConflict
- B. HasError
- C. HasCollision
- D. HasDataError

Answer : A

### Q15. What is a DiffGram?

- A. XML file containing both the original and current values for the data.
- B. XML file containing the difference between original and current data.
- C. DataSet loaded with two XML files, resulting in the difference being current.
- D. DataSet loaded with an XML file and the original values from the data source.

Answer : A

### What ASP.NET object encapsulates the state of the client and the browser?

- A. Application object
- B. Session object
- C. Response object.
- D. Request object.
- E. Server object

Answer : B

### Q16. What method(s) must be used with the Application object to ensure that only one process accesses a variable at a time?

- A. Synchronize()
- B. Lock() and UnLock()
- C. ThreadLock
- D. Synchronize.

Answer : B

### Q17. Which object can help you maintain data across users?

- A. The Session object.
- B. The Application object.
- C. The Response object.
- D. The Request object.
- E. The Server object

Answer : B

### Q18. What must be done before you can consume a web service?

- A. Build a proxy library by using the TlbImp.exe utility.
- B. Build a proxy library by using the Disco.exe utility.
- C. Build a proxy library by using the csc.exe utility.
- D. Build a proxy library by using the wsdl.exe utility

Answer : D

### Q19. What control is used to validate that two fields are equal?

- A. RequiredFieldValidator
