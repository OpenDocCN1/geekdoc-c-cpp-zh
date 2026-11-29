
to look up the row in the clustered index. Just as with any optimization, you must decide whether included columns are worth the additional maintenance that must occur when data in the table is modified.

## Filtered Indexes

Introduced in SQL Server 2008, filtered indexes can be used to reduce the size of a B-Tree. Consider a case in which you have a table of statuses. At any time, less than 5 percent of the statuses are pending. To process pending requests, you often want to select only those rows in which the status is pending. By adding a filtered index (essentially an index with a WHERE clause), you can once again limit the amount of data in the B-Tree. Rather than scanning millions of rows to search for pending statuses, you have to navigate only the filtered index to find those rows.

Filtered indexes are also useful in conjunction with another feature, known as sparse columns. In the case of sparse columns, you might have a table with 1,500 columns, but for each row, only 5 percent of the columns contain data. By creating a filtered index and specifying that the WHERE column IS NOT NULL, you create a B-Tree with only those rows that contain data.

## Primary XML and Secondary XML Indexes

The XML data type was introduced in SQL Server 2005 and enables the storage of XML documents or fragments in a table column. To provide reasonable performance when querying the XML data, you must create one or more XML indexes. If XML indexes are not created, the entire XML document must be loaded into an XML Document Object Model (DOM) and searched. By the proper application of XML indexes, you can avoid the overhead of creating an XML DOM for each row you examine. The four types of XML indexes and the data access patterns they support are discussed later in this lesson.

## Spatial Indexes

The GEOGRAPHY data type and GEOMETRY data type were introduced in SQL Server 2005 and represent coordinate-type data. A specialized index type known as a spatial index is important for good performance when querying spatial data. The process of creating spatial indexes is examined later in this lesson.

## Full-Text Indexes

Full-text indexes enable the efficient searching of text data, often by using words that occur near each other in the text, by specifying fuzzy search criteria, or even by requesting a word inflectionally generated from another word. For example, if you asked for “drive,” you would be returned “drives,” “drove,” “driving,” and “driven.”

## Columnstore Indexes

A new index type added in SQL Server 2012 is the columnstore index. This index does not use the B-Tree structure but rather uses a column-oriented storage that is very efficient for data warehouse operations.

- Quick Check
  - Which index type stores the actual table data at the leaf-level data page?
- Quick Check Answer
  - A clustered index stores the actual data at the leaf-level data page.

## Designing Indexes for Efficient Retrieval

When you are designing your indexes, there are additional considerations for improving performance. These considerations apply to both clustered and non-clustered indexes.

When constructing multicolumn indexes, always list equality columns before you list inequality columns. Equality columns are those columns that are listed in a WHERE clause with an equals sign (=). Inequality columns might be listed as greater than (>) or BETWEEN.

When choosing the order of equality columns, always list the most selective column first. After listing all equality columns, continue by listing inequality columns, listing the most selective first.

If you are joining to another table, you should index the column that is used to join to the other table. This provides another very efficient filtering.

## Clustered Indexes

There are three cases in which a clustered index is the most efficient index for retrieving data:

- Queries that return a large percentage of the columns in the table
- Queries that return a single row based on the clustered index key
- Queries that return range-based data

When inserting data, if the clustered index key is a sequentially increasing value, inserts are appended to the last data page. This reduces page splits. Splitting pages is a resource-intensive operation that can degrade performance.

## Non-Clustered Indexes

There are two cases in which a non-clustered index is the most efficient index for retrieving data:

- Queries that return few rows
- Queries that can be covered by the index

**NOTE COVERING INDEXES AND EFFICIENCY**

Although every clustered index is a covering index (that is, the query can be satisfied only by accessing the index), a clustered index is often not the most efficient index. A clustered index by definition must return the entire row of data. A covering non-clustered index might require only a subset of columns from the table to satisfy the query. Because the non-clustered index has more rows per page than a clustered index, less disk I/O is required to satisfy the query.

## Covering Indexes

To create efficient covering indexes, consider using INCLUDE columns for columns in the SELECT list that are not already part of the key columns.

## Filtered Indexes

There are two cases in which a filtered index is the most efficient index for retrieving data:

- When combined with sparse columns to locate specific non-null rows
- When queries that are a small subset of the rows are selected often

## Primary XML and Secondary XML Indexes

When XML data is stored in a column with the XML data type, access to the individual nodes within an XML document can be slow. The XML data type columns can't be indexed by using the non-clustered index type. XML indexes are specifically designed for indexing this complex data type.

The first XML index must be a primary XML index type. The primary XML index builds a nodes table. For each element in the XML document, there will be one row in the nodes table. Therefore, if you have many rows, each of which contains an XML document with many nodes, the size of the XML index can be quite large. This can be seen in the definition of the XML index shown in Table 10-1.

TABLE 10-1 Primary XML Index Nodes Table

| Column Name | Column Description | Data Type |
|---|---|---|
| Id | node identifier in ordpath format | varbinary(900) |
| Nid | node name (tokenized) | int |
| Tagname | tag name | nvarchar(4000) |
| Taguri | tag uri | nvarchar(4000) |
| Tid | node data type (tokenized) | int |
| value | first portion of the node value | sql_variant |
| Lvalue | long node value (pointer) | nvarchar(max) |
| Hid | path (tokenized) | varchar(900) |
| Xsinil | is it NULL (xsinil) | Bit |
| xsitype | does it exist xsi:type | Bit |
| pk1 | primary key of the base table | int |

In addition to the primary XML index, there are three secondary XML index types:

- The PATH secondary XML index consists of a regular non-clustered index on the hid and value columns. This index supports operations such as the .exist() method of the XML data type.

- The PROPERTY secondary XML index consists of a regular non-clustered index on the pk1, hid, and value columns. This index is useful for searching for nodes that have particular values.

- The VALUE secondary XML index consists of a regular non-clustered index on the value and hid columns. This is essentially the reverse of the PATH index and is most useful if you are searching for descendant nodes for a given PATH.

## Full-Text Indexes and Semantic Searches

SQL Server provides the functionality to create special indexes on char, varchar, nchar, nvarchar, text, ntext, image, xml, varbinary, and varbinary(max) data types. These are not B-Tree style indexes; rather, they are token-based functional indexes that store information about significant words, where they exist within text within a column or table in the database.

Only one full-text index is allowed per table, and it contains all the tokens for all columns that were indexed for that table. This enables you to search for words in one column that have significant words in other columns in an efficient manner. Full-text search also enables you to perform inflectional searching. Searching for the word “Runtime” would also return rows that contained “run-time,” “run-time’s,” “run-times,” “run-times,” and so on. This can be a very powerful feature and one that would be impossible to implement by using traditional T-SQL constructs.

Full-text indexes use IFilters to perform the internal word breaking, stemming, and other grammatical work. Some default IFilters are installed (XML, HTML, and Office 2007), and additional IFilters can be installed manually, such as those for Office 2010 and Adobe products.

> MORE INFO FULL-TEXT SEARCH VS. SEMANTIC SEARCH
>
> You can learn more about semantic search at http://msdn.microsoft.com/en-us/library/gg492075.aspx. System catalog views for full-text and semantic search can be found at http://msdn.microsoft.com/en-us/library/cc280702.aspx.
