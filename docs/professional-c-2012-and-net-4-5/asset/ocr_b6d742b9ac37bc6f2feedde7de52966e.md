All private and protected members have been removed in order to concentrate on the public interface. The ProductDataTable and ProductRow definitions show the positions of two nested classes, which will be implemented next. You review the code for these classes after a brief explanation of the DataSet-derived class.

The Products constructor calls a private method, InitClass, which constructs an instance of the DataTable-derived class ProductDataTable, and adds the table to the Tables collection of the DataSet class. The Products data table can be accessed by the following code:

```
DataSet ds = new Products();
DataTable products = ds.Tables["Products"];
```

Alternatively, you can simply use the property Product, available on the derived DataSet object:

```
DataTable products = ds.Product;
```

Because the Product property is strongly typed, you could use ProductDataTable rather than the DataTable reference shown in the previous code.

The ProductDataTable class includes far more code (note that this is an abridged version):

```
[global::System.CodeDom.Compiler.GeneratedCodeAttribute("System.Data.Design.TypedDataSetGenerator", "2.0.0.0")]
[global::System.Serializable()]
[global::System.Xml.Serialization.XmlSchemaProviderAttribute("GetTypedTableSchema")]
public partial class ProductDataTable : global::System.Data.DataTable, global::System.Collections.IEnumerable {
    private global::System.Data.DataColumn columnProductID;
    private global::System.Data.DataColumn columnProductName;
    private global::System.Data.DataColumn columnSupplierID;
    private global::System.Data.DataColumn columnCategoryID;
    private global::System.Data.DataColumn columnQuantityPerUnit;
    private global::System.Data.DataColumn columnUnitPrice;
    private global::System.Data.DataColumn columnUnitsInStock;
    private global::System.Data.DataColumn columnUnitsOnOrder;
    private global::System.Data.DataColumn columnReorderLevel;
    private global::System.Data.DataColumn columnDiscontinued;

    [global::System.Diagnostics.DebuggerNonUserCodeAttribute()]
    public ProductDataTable() {
        this.TableName = "Product";
        this.BeginInit();
        this.EndInit();
    }
```

The ProductDataTable class, derived from DataTable and implementing the IEnumerable interface, defines a private DataColumn instance for each of the columns within the table. These are initialized again from the constructor by calling the private InitClass member. Each column is used by the DataRow class (which is described shortly):

```
[global::System.Diagnostics.DebuggerNonUserCodeAttribute()]
[global::System.ComponentModel.Browsable(false)]
public int Count {
```