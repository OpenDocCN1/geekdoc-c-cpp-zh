
| Method | Description |
| :--- | :--- |
| `boolean absolute(int row)` | Moves the cursor to the given row number in this ResultSet object. |
| `void afterLast()` | Moves the cursor to the end of this ResultSet object, just after the last row. |
| `void beforeFirst()` | Moves the cursor to the front of this ResultSet object, just before the first row. |
| `boolean first()` | Moves the cursor to the first row in this ResultSet object. |
| `boolean last()` | Moves the cursor to the last row in this ResultSet object. |
| `boolean next()` | Moves the cursor down one row from its current position. |
| `boolean previous()` | Moves the cursor to the previous row in this ResultSet object. |
| `boolean relative(int rows)` | Moves the cursor a relative number of rows, either positive or negative. |

The second parameter indicates that the result set is updatable, and any changes you make to the result set are automatically written back to the database. You can use any of the methods listed in Table 4-5 to update the result set, and thus update the underlying database.

| Method | Description |
| :--- | :--- |
| `void cancelRowUpdates()` | Cancels the updates made to the current row in this ResultSet object. |
| `void deleteRow()` | Deletes the current row from this ResultSet object and from the underlying database. |
| `void insertRow()` | Inserts the contents of the insert row into this ResultSet object and into the database. |
| `void moveToCurrentRow()` | Moves the cursor to the remembered cursor position, usually the current row. |
| `void moveToInsertRow()` | Moves the cursor to the insert row. |
| `void refreshRow()` | Refreshes the current row with its most recent value in the database. |
| `void updateRow()` | Updates the underlying database with the new contents of the current row of this ResultSet object. |

### Deleting a row

To delete a row from a result set, use one of the navigation methods in Table 4-4 to move to the row you want to delete, and then use the deleteRow method to delete the row. Here's code that deletes the third row in the result set:

```
try
{
    rs.absolute(3);
    rs.deleteRow();
}
catch (SQLException e)
{
    System.out.println(e.getMessage());
    System.exit(0);
}
```

### Updating the value of a row column

To update the value of a row column, navigate to the row you want to update, and then use one of the updater methods listed in Table 4-6 to change one or more column values. Finally, call updateRow to apply the changes. For example:

```
try
{
    rs.absolute(6);
    rs.updateInt("year", 1975);
    rs.updateRow();
}
catch (SQLException e)
{
    System.out.println(e.getMessage());
    System.exit(0);
}
```

Here the year column of the sixth row in the result set is changed to 1975.

Table 4-6 Update Methods of the ResultSet Interface

| Update by Column Name | Update by Column Index |
| :--- | :--- |
| void updateBigDecimal(String columnName, BigDecimal value) | void updateBigDecimal(int columnIndex, BigDecimal value) |
| void updateBoolean(String columnName, boolean value) | void updateBoolean(int columnIndex, boolean value) |
| void updateDate(String columnName, Date value) | void updateDate(int columnIndex, Date value) |
| void updateDouble(String columnName, double value) | void updateDouble(int columnIndex, double value) |
| void updateFloat(String columnName, float value) | void updateFloat(int columnIndex, float value) |
| void updateInt(String columnName, int value) | void updateInt(int columnIndex, int value) |
| void updateLong(String columnName, long value) | void updateLong(int columnIndex, long value) |
| void updateShort(String columnName, short value) | void updateShort(int columnIndex, short value) |
| void updateString(String columnName, String value) | void updateString(int columnIndex, String value) |

### Inserting a row

To insert a row, you use a special row in the result set called the *insert row*. First, call the `moveToInsertRow` method to move the cursor to the insert row. Then use update methods to set the value for each column in the insert row. You then call the `insertRow` method to copy the insert row into the result set, which in turn writes a new row to the database. And finally, call `moveToCurrentRow` to move back to the previous position in the result set.

Here's an example:

```
try
{
    rs.moveToInsertRow();
    rs.updateString("title",
        "Monty Python and the Holy Grail");
    rs.updateInt("year", 1975);
    rs.updateDouble("price", 13.95);
    rs.insertRow();
    rs.moveToCurrentRow();
}
catch (SQLException e)
{
    System.out.println(e.getMessage());
    System.exit(0);
}
```

## Chapter 5: Working with XML

### In This Chapter

- Understanding XML
- Defining structure with DTD
- Looking at DOM and SAX
- Reading a document into memory
- Navigating a document
- Getting attribute and element values

In this chapter, you find out how to work with Extensible Markup Language (XML) — the best thing to happen to computing since the invention of the vacuum tube (at least, according to some overenthusiastic prognosticators).

This chapter focuses on the basics of reading an XML document into memory and extracting data from it. With the background in this chapter, you shouldn’t have much trouble studying the API documentation on your own to find out more about XML programming.

### Defining XML

Most computer-industry pundits agree that XML will completely change the way you work with computers. Here are just some of the ways XML will revolutionize the world of computers:

- Unlock the vast warehouses of data that are locked up in the vaults of corporate mainframe computers
- Enable every electronic device on the planet, from the most complex supercomputers to desktop computers to cellphones to wristwatches, to communicate with one another
- Allow every computer program ever written to exchange data with every other computer program ever written
- Probably cure cancer and solve the budget deficit, too

Yawn.

So what is XML, really? Simply put, XML is a way to store and exchange information in a standardized way that’s easy to create, retrieve, and transfer between different types of computer systems or programs.

When XML is stored in a file, the file is usually given the extension .xml.

### Tags

Like Hypertext Markup Language (HTML), XML uses tags to mark the data. Here's a bit of XML that describes a book:

```xml
<Book>
    <Title>Java All-In-One For Dummies</Title>
    <Author>Lowe</Author>
</Book>
```

This chunk of XML defines an element called Book, which contains information for a single book. The Book element in turn contains two subordinate elements: Title and Author.

Notice that each element begins with a tag that lists the element's name. This tag is called the start tag. The element ends with an element that repeats the element name, preceded by a slash — an end tag.

Everything that appears between the start tag and the end tag is the element's content, which can consist of text data or one or more additional elements. In the latter case, the additional elements nested within an element are called child elements, and the element that contains them is called the parent element.

The highest-level element in an XML document is called the root element. A properly formed XML document consists of a single root element, which can contain elements nested within it. Suppose that you want to create an XML document with information about two movies. The XML document might look something like this:

```xml
<Movies>
    <Movie>
        <Title>It's a Wonderful Life</Title>
        <Year>1946</Year>
        <Price>14.95</Price>
    </Movie>
    <Movie>
        <Title>Young Frankenstein</Title>
        <Year>1974</Year>
        <Price>16.95</Price>
    </Movie>
</Movies>
```

Here the root element named Movies contains two Movie elements, each of which contains Title, Year, and Price elements.
