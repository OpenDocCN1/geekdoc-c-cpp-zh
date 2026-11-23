
New row updated and new RegionID assigned by database

- 1 Eastern Unchanged
- 2 Western Unchanged
- 3 Northern Unchanged
- 4 Southern Unchanged
- 5 North West Unchanged

Look at the last row in the DataTable. The RegionID had been set in code to 999, but after executing the RegionInsert stored procedure, the value has been changed to 5. This is intentional — the database will often generate primary keys for you, and the updated data in the DataTable appears because the SqlCommand definition within the source code has the UpdatedRowSource property set to UpdateRowSource.OutputParameters:

```
SqlCommand aCommand = new SqlCommand("RegionInsert", conn);
aCommand.CommandType = CommandType.StoredProcedure;
aCommand.Parameters.Add(new SqlParameter("@RegionDescription",
SqlDbType.NChar,
50,
"RegionDescription"));
aCommand.Parameters.Add(new SqlParameter("@RegionID",
SqlDbType.Int,
0,
ParameterDirection.Output,
false,
0,
0,
"RegionID", // Defines the SOURCE column
DataRowVersion.Default,
null));
aCommand.UpdatedRowSource = UpdateRowSource.OutputParameters;
```

What this means is that whenever a data adapter issues this command, the output parameters should be mapped to the source row, which in this instance was a row in a DataTable. The flags states what data should be updated — the stored procedure has an output parameter that is mapped to the DataRow. The following table shows the values for UpdateRowSource.

| UPDATEROWSOURCE VALUE | DESCRIPTION |
|---|---|
| Both | A stored procedure might return output parameters and also a complete database record. Both of these data sources are used to update the source row. |
| FirstReturnedRecord | This implies that the command returns a single record, and that the contents of that record should be merged into the original source DataRow. This is useful where a given table has a number of default (or computed) columns because after an INSERT statement these need to be synchronized with the DataRow on the client. An example might be 'INSERT [columns] INTO [table] WITH (primarykey), then 'SELECT [columns] FROM [table] WHERE [primarykey]'. The returned record would then be merged into the original row. |
| None | All data returned from the command is discarded. |
| OutputParameters | Any output parameters from the command are mapped onto the appropriate column(s) in the DataRow. |

## Updating an Existing Row

Updating an existing row within the DataTable is just a case of using the DataRow class's indexer with either a column name or column number, as shown in the following code:

```
r["RegionDescription"]="North West England";
r[4] = "North West England";
```

Both of these statements are equivalent (in this example):

| | | |
|---|---|---|
| Changed RegionID 5 description | | |
| 1 | Eastern | Unchanged |
| 2 | Western | Unchanged |
| 3 | Northern | Unchanged |
| 4 | Southern | Unchanged |
| 5 | North West England | Modified |

Prior to updating the database, the row updated has its state set to Modified as shown.

## Deleting a Row

Deleting a row is a matter of calling the Delete() method:

```
r.Delete();
```

A deleted row has its row state set to Deleted, but you cannot read columns from the deleted DataRow because they are no longer valid. When the adapter's Update() method is called, all deleted rows will use the DeleteCommand, which in this instance executes the RegionDelete stored procedure.

## Writing XML Output

As you have seen already, the DataSet class has great support for defining its schema in XML, and just as you can read data from an XML document, you can also write data to an XML document.

The DataSet.WriteXml() method enables you to output various parts of the data stored within the DataSet. You can elect to output just the data, or the data and the schema. The following code shows an example of both for the Region example shown earlier:

```
ds.WriteXml("..\\WithoutSchema.xml");
ds.WriteXml("..\\WithSchema.xml", XmlWriteMode.WriteSchema);
```

The first file, WithoutSchema.xml, is written here:

```
<?xml version="1.0" standalone="yes"?>
<NewDataSet>
  <Region>
    <RegionID>1</RegionID>
    <RegionDescription>Eastern</RegionDescription>
  </Region>
  <Region>
    <RegionID>2</RegionID>
    <RegionDescription>Western</RegionDescription>
  </Region>
  <Region>
    <RegionID>3</RegionID>
    <RegionDescription>Northern</RegionDescription>
  </Region>
  <Region>
    <RegionID>4</RegionID>
    <RegionDescription>Southern</RegionDescription>
  </Region>
</NewDataSet>
```

The closing tag on RegionDescription is over to the right of the page because the database column is defined as NCHAR(50), which is a 50-character string padded with spaces.

The output produced in the WithSchema.xml file includes the XML schema for the DataSet as well as the data itself:

```
<?xml version="1.0" standalone="yes"?>
<NewDataSet>
  <xs:schema id="NewDataSet" xmlns="" xmlns:xs="http://www.w3.org/2001/XMLSchema"
    xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
    <xs:element name="NewDataSet" msdata:IsDataSet="true" msdata:MainDataTable="NewDataSet" msdata:UseLocale="false">
      <xs:complexType>
        <xs:choice maxOccurs="unbounded">
          <xs:element name="Region">
            <xs:complexType>
              <xs:sequence>
                <xs:element name="RegionID" msdata:AutoIncrement="true" msdata:AutoIncrementSeed="-1" msdata:AutoIncrementStep="-1" type="xs:int" />
                <xs:element name="RegionDescription" type="xs:string" minOccurs="0" />
              </xs:sequence>
            </xs:complexType>
          </xs:element>
        </xs:choice>
      </xs:complexType>
    </xs:element>
  </xs:schema>
  <Region>
    <RegionID>1</RegionID>
    <RegionDescription>Eastern</RegionDescription>
  </Region>
  <Region>
    <RegionID>2</RegionID>
    <RegionDescription>Western</RegionDescription>
  </Region>
  <Region>
    <RegionID>3</RegionID>
    <RegionDescription>Northern</RegionDescription>
  </Region>
  <Region>
    <RegionID>4</RegionID>
    <RegionDescription>Southern</RegionDescription>
  </Region>
</NewDataSet>
```

code download WithoutSchema.xml

Note the use in this file of the msdata schema, which defines extra attributes for columns within a DataSet, such as AutoIncrement and AutoIncrementSeed — these attributes correspond directly to the properties definable on a DataColumn class.

## WORKING WITH ADO.NET

This section addresses some common scenarios when developing data access applications with ADO.NET.

## Tiered Development

Producing an application that interacts with data is often done by splitting up the application into tiers. A common model is to have an application tier (the front end), a data services tier, and the database itself.

One of the difficulties with this model is deciding what data to transport between your tiers as well as figuring out the format in which the data should be transported. With ADO.NET, you will be pleased to learn that these wrinkles have been ironed out, and support for this style of architecture is part of the design.

One of the things that is much better in ADO.NET than OLE DB is the support for copying an entire record set. In .NET, it is easy to copy a DataSet:

```
DataSet source = (some dataset);
DataSet dest = source.Copy();
```

This creates an exact copy of the source DataSet — each DataTable, DataColumn, DataRow, and Relation will be copied, and all data will be in exactly the same state as it was in the source. If all you want to copy is the schema of the DataSet, you can use the following code:

```
DataSet source = (some dataset);
DataSet dest = source.Clone();
```

This again copies all tables, relations, and so on. However, each copied DataTable will be empty. This process really could not be more straightforward.

A common requirement when writing a tiered system, whether based on a Windows client application or the Web, is to be able to ship as little data as possible between tiers. This reduces the amount of resources consumed.

To cope with this requirement, the DataSet class has the GetChanges() method. This simple method performs a huge amount of work, and returns a DataSet with only the changed rows from the source data set. This is ideal for passing data between tiers because only a minimal set of data has to be passed along.

The following example shows how to generate a “changes” DataSet:

```
DataSet source = (some dataset);
DataSet dest = source.GetChanges();
```

Again, this is trivial. Under the hood, things are a little more interesting. There are two overloads of the GetChanges() method. One overload takes a value of the DataRowState enumeration, and returns only rows that correspond to that state (or states). GetChanges() simply calls GetChanges(Deleted | Modified | Added), and first checks to ensure that there are some changes by calling HasChanges(). If no changes have been made, null is returned to the caller immediately.

The next operation is to clone the current DataSet. Once this is done, the new DataSet is set up to ignore constraint violations (EnforceConstraints = false), and then each changed row for every table is copied into the new DataSet.

When you have a DataSet that just contains changes, you can then move these off to the data services tier for processing. After the data has been updated in the database, the “changes” DataSet can be returned to the caller (for example, there might be some output parameters from the stored procedures that have updated values in the columns). These changes can then be merged into the original DataSet using the Merge() method. Figure 30-9 depicts this sequence of operations.

![](img/70ec1e507fa16a933b9a183760a019c9_917_0.png)
