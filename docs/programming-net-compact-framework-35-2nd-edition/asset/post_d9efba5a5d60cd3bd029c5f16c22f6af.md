
be made when the Load method is executed; that is, the connection string value will be a parameter of the Load method.

You might ask, why not specify the connection string when the data set is created? Why not write an overload of the data set's constructor that takes the connection string as a parameter? We mentioned the answer earlier in this chapter; data sets are not provider-specific and they have no knowledge of where their data came from. Therefore, the data set class does not have a connection or ConnectionString property to set. It is the adapters that have a connection property, and it is there that we must specify the ConnectionString value.

Thus, we move the code for loading the data set from the form's menu event handler into the data set's newly defined Load method. The best location for the Load method is in SalesData.cs, not SalesData.Designer.cs. When the Designer wrote the data set class, it spread the code over the two files mentioned in the preceding sentence. SalesData.cs contains a skeleton partial class and is the place for our code. The other file is where the Designer writes its share of the class; we should not modify that file.

The contents of SalesData.cs are shown in Listing 6.20, and the revised menu handler is shown in Listing 6.21.

## Listing 6.20: Partial Class Code for the Typed Data Set

```csharp
using System;
using System.Data;
using System.Data.SqlClient;
using TypedDataSet.SalesDataTableAdapters;

namespace TypedDataSet
{
    public partial class SalesData
    {
        public void Load(string connectionString)
        {
            EmployeesTableAdapter daptEmployee =
                new EmployeesTableAdapter();
            CustomersTableAdapter daptCustomer =
                new CustomersTableAdapter();
            ProductsTableAdapter daptProduct =
                new ProductsTableAdapter();
            OrdersTableAdapter daptOrder =
                new OrdersTableAdapter();
            Order_DetailsTableAdapter daptDetail =
                new Order_DetailsTableAdapter();
            daptEmployee.Connection.ConnectionString =
                daptCustomer.Connection.ConnectionString =
                daptProduct.Connection.ConnectionString =
                daptOrder.Connection.ConnectionString =
                daptDetail.Connection.ConnectionString =
                connectionString;

            daptEmployee.Fill(this.Employees);
            daptCustomer.Fill(this.Customers);
            daptProduct.Fill(this.Products);
            daptOrder.Fill(this.Orders);
            daptDetail.Fill(this.Order_Details);
        }
    }
}
```

## Listing 6.21: Revised Menu Selection Handler

```csharp
private void mnuLoadDataSet_Click(object sender,
    EventArgs e)
{
    string connectionString =
        string.Format("{0};{1};{2};",
            "Data Source=RIMROCK",
            "Initial Catalog=Northwind",
            "Integrated Security=SSPI");

    SalesData dsetSales = new SalesData();

    dsetSales.Load(connectionString);

    dgrdOrders.DataSource =
        dsetSales.Employees
        .FindByEmployeeID(1).GetOrdersRows();
}
```

So, we now have a data set containing five data tables and five data adapters that support those tables. Thus, we could update the data in the data tables and propagate the changes back to the data source by using the same methods that were available with the untyped data source, as we did earlier in this chapter.

All of this raises the question of combining the last two subjects that we just discussed. Can we have a typed data set that uses a multi SELECT stored procedure to retrieve multiple tables of information for display only? The answer is yes, but we must do a few steps slightly differently.

Since we are dealing with multiple result sets of read-only data from a single command, a data adapter is of no benefit. In design mode, when we right-click on the typed data set's design surface, we should choose new table rather than new table adapter. The bad news is, the Designer will give us less help designing a table than designing a table adapter; the good news is, we will need to write less code.

We can write less code because the Designer always writes a Load method for typed data sets; not one that we could use before but one that we can use now. This Load method takes two parameters: one is the data reader that will pull the result sets of the multi SELECT stored procedure, and another is an array referencing the data tables to be filled. You can use the ADO.NET code shown earlier in this chapter to create the necessary connection and command objects, add the command parameter(s) to the command, and invoke ExecuteReader to generate the necessary data reader. This, in turn, puts you in a position to invoke the Load method.

> **NOTE**
> 
> Programming with ADO.NET for Microsoft SQL Server is similar to programming for Microsoft SQL Server CE. The namespaces are different and the class names are different, but their PMEs are mostly the same. The major differences are caused by the different capabilities of the two engines, not by the classes themselves. Connectivity, security, stored procedures, advanced data integrity, concurrency, and differences in schema definition combine to make programming for SQL Server different from programming for SQL Server CE.

## 6.5 Web Services

Every day millions of people around the world access Web pages in search of information. Many of these pages contain executable code that gathers the information, formats it into text-based HTML, and returns it to the browser. And for almost as long as people have been doing this, application developers have been asking, “If I can do this, why can’t my application do it and do it in an object-oriented way?” That is, “Why can’t my application post a request for information to a Web page and receive the response from that page by creating objects and invoking their methods and then, like HTML, send and receive the request/response by using a text-based format so that the process can be platform-independent?”

Out of the desire for platform-independent, standards-based, Web-based exchange of data came Web services. Out of the desire for an object-oriented invocation of these Web services came the Visual Studio .NET development tools we are about to discuss.

### 6.5.1 XML, XSD, and SOAP

The World Wide Web Consortium publishes a format standard for text-based data exchange. This standard specifies both a format for exchanging data (XML) and a format for specifying the schema of that data (XSD). Web services use these formats to send and receive data. Figure 6.29 shows an XML document containing catalog and product information. Figure 6.30 shows the schema (which is itself XML) for the XML document shown in Figure 6.29.

For the sender and the receiver to be able to transmit the data not just as XML but in an object-oriented fashion (i.e., sending the data as input parameters, output parameters, and return values of class methods), some additional information must be added into each XML transmission. This additional information is formatted in SOAP.

Microsoft defines a Web service as “A URL addressable set of functionality that is exposed over a network to serve as a building block of creativity.

```
Browse - DataSupplier Web Service http://localhost...northwinddata]
-- <NewDataSet xmlns="">
-- <Categories diffgr:id="Categories1" msdata:rowOrder="0">
<CategoryID>1</CategoryID>
<CategoryName>Beverages</CategoryName>
<Description>Soft drinks, coffees, teas, beers, and ales</Description>
<Picture>FrwVvAAAAAANAA4FAAhAP//99CaXrTY)
rowguid="4023b917-954c-4401-bc7f-30b37590c4c6</rowguid>
</Categories>
-- <Categories diffgr:id="Categories2" msdata:rowOrder="1">
<CategoryID>2</CategoryID>
<CategoryName>Condiments</CategoryName>
<Description>Sweet and savory sauces, relishes, spreads, and seasonings</Description>
<Picture>FrwVvAAAAAANAA4FAAhAP//99CaXrTY)
rowguid="b0756b-2109-4057-950a-a5eaddb370df</rowguid>
</Categories>
```

FIGURE 6.29: An XML Document

```xml
<!-- xs:schema id="NewDataSet" xmlns=""
xmlns:xs="http://www.w3.org/2001/XMLSchema"
xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
<!-- xs:element name="NewDataSet" msdata:IsDataSet="True">
<!-- xs:complexType>
<!-- xs:choice maxOccurs="unbounded">
<!-- xs:element name="Categories">
<!-- xs:complexType>
<!-- xs:sequence>
<!-- xs:element name="CategoryID"
type="xs:int" minOccurs="0"/>
<!-- xs:element name="CategoryName"
type="xs:string" minOccurs="0"/>
<!-- xs:element name="Description"
type="xs:string" minOccurs="0"/>
<!-- xs:element name="Picture"
type="xs:base64Binary"
minOccurs="0"/>
<!-- xs:element name="rowguid"
msdata:DataType="System.Guid, mscorlib, Version=1.0.5000.0, Culture=neutral, PublicKeyToken="B77a5c561934e089" -->
```

Figure 6.30: The XSD Schema for the Document in Figure 6.29

in distributed applications. “That is, a Web service is a Web site, and at that Web site are .aspx pages containing class definitions of objects that can be instantiated and accessed via the Internet. From the perspective of a .NET Compact Framework client, the client instantiates client-side objects that represent those server-side classes and then sets properties and invokes methods. A client-side object that represents a Web service is referred to as the proxy object.

Visual Studio .NET will generate proxy object code for you. That code substitutes the transmission of the SOAP messages between the client and the Web site for the method calls you write. That is, the proxy code generates and transmits the XML necessary to invoke the server-side method and parses the returned XML to extract output parameters and the return value.

As the application developer, you code instantiations of objects and invocations of their methods; as an executing assembly, your application posts XML to a URL.

To illustrate the relationship between what you code and what is transmitted, let’s write a Web services application. Our intent in this book is not
