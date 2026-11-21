+   2.4. In the Name text box, type **ProductDetailsContracts**.

+   2.5. Click OK.

+   2.6. On the File menu, click Save ProductDetailsContracts.

+   2.7. In the Save Project dialog box, in the Location text box specify the \Microsoft Press\Visual CSharp Step By Step\Chapter 29 folder under your Documents folder.

+   2.8. Click Save.

+   3. On the Project menu, click Add Reference.

+   4. In the Add Reference dialog box, click the .NET tab. Select the System.Data.Linq, System.ServiceModel, System.ServiceModel.Web, and System.Runtime.Serialization assemblies and then click OK.

+   5. In Solution Explorer, right-click the Class1.cs file and then click Rename. Change the name of the file to **Product.cs**. Allow Visual Studio to change all references to Class1 to Product when prompted.

+   6. Double-click the Product.cs file to display it in the Code and Text Editor window if it is not already open.

+   7. In the Product.cs file, add the following using statements to the list at the top:

```
using System.Runtime.Serialization;
using System.Data.Linq.Mapping;
```

+   8. Prefix the Product class with the Table and DataContract attributes, as shown here in bold:

```
[Table(Name="Products")]
[DataContract]
public class Product
{
}
```

You will use LINQ to SQL to retrieve the data from the Northwind database. Recall from Chapter 25 that the Table attribute marks the class as an Entity class. The table is called Products in the Northwind database.

+   9. Add the properties shown next in bold to the Product class. Make sure that you prefix each property with the Column and DataMember attributes. Notice that some of these properties are nullable.

```
[DataContract]
public class Product
{
    [Column]
    [DataMember]
    public int ProductID { get; set; }

    [Column]
```