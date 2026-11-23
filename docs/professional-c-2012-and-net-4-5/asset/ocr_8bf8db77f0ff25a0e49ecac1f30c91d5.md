exchanged with applications and systems that are not even aware of ADO.NET. Because of the importance of XML in ADO.NET, some powerful features in ADO.NET allow the reading and writing of XML documents. The System.Xml namespace also contains classes that can consume or utilize ADO.NET relational data.

The database used for the examples is from the AdventureWorksLT sample application. The sample database can be downloaded from codeplex.com/SqlServerSamples. Note that there are several versions of the AdventureWorks database. Most will work, but the LT version is simplified and more than adequate for the purposes of this chapter.

# Converting ADO.NET Data to XML

The first example uses ADO.NET, streams, and XML to pull some data from the database into a DataSet, load an XmlDocument object with the XML from the DataSet, and load the XML into a text box. To run the next few examples, you need to add the following using statements:

```
using System.Data;
using System.Xml;
using System.Data.SqlClient;
using System.IO;
```

The connection string is defined as a module-level variable:

```
string _connectString = "Server=.\\SQLExpress;
Database=AdventureWorksLT;Trusted_Connection=Yes";
```

The ADO.NET samples have a DataGrid object added to the forms. This enables you to see the data in the ADO.NET DataSet because it is bound to the grid, as well as the data from the generated XML documents that you load in the text box. The code for the first example follows. The first step in the examples is to create the standard ADO.NET objects to produce a DataSet object. After the data set has been created, it is bound to the grid (frmADO20.cs):

```
private void button1_Click(object sender, EventArgs e)
{
    XmlDocument doc = new XmlDocument();
    DataSet da = new DataSet("XMLProducts");
    SqlConnection conn = new SqlConnection(_connectString);
    SqlDataAdapter da = new SqlDataAdapter(
    "SELECT Name, StandardCost FROM SalesLT.Product", conn);
    //fill the dataset
    da.Fill(ds, "Products");
    //load data into grid
    dataGridView1.DataSource = ds.Tables["Products"];
}
```

After you create the ADO.NET objects and bind to the grid, you instantiate a MemoryStream object, a StreamReader object, and a StreamWriter object. The StreamReader and StreamWriter objects will use the MemoryStream to move the XML around:

```
MemoryStream memStrm=new MemoryStream();
StreamReader strmRead=new StreamReader(memStrm);
StreamWriter strmWrite=new StreamWriter(memStrm);
```

You use a MemoryStream so that you don't have to write anything to disk; however, you could have used any object that was based on the Stream class, such as FileStream.

This next step is where the XML is generated. You call the WriteXml method from the DataSet class. This method generates an XML document. WriteXml has two overloads: one takes a string with the file path