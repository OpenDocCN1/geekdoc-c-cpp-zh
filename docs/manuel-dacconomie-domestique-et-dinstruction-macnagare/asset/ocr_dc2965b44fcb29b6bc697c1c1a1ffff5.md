| Lvalue | long node value (pointer) | nvarchar(max) |
| :--- | :--- | :--- |
| Hid | path (tokenized) | varchar(900) |
| Xsinil | is it NULL (xsinil) | Bit |
| xsi:type | does it use xsi:type | Bit |
| pk1 | primary key of the base table | int |

In addition to the primary XML index, there are three secondary XML index types:

+   - The PATH secondary XML index consists of a regular non-clustered index on the hid and value columns. This index supports operations such as the .exist() method of the XML data type.
+   - The PROPERTY secondary XML index consists of a regular non-clustered index on the pk1, hid, and value columns. This index is useful for searching for nodes that have particular values.
+   - The VALUE secondary XML index consists of a regular non-clustered index on the value and hid columns. This is essentially the reverse of the PATH index and is most useful if you are searching for descendant nodes for a given PATH.

# Full-Text Indexes and Semantic Searches

SQL Server provides the functionality to create special indexes on char, varchar, nchar, nvarchar, text, ntext, image, xml, varbinary, and varbinary(max) data types. These are not B-Tree style indexes; rather, they are token-based functional indexes that store information about significant words, where they exist within text within a column or table in the database.

Only one full-text index is allowed per table, and it contains all the tokens for all columns that were indexed for that table. This enables you to search for words in one column that have significant words in other columns in an efficient manner. Full-text search also enables you to perform inflectional searching. Searching for the word “Runtime” would also return rows that contained “run-time,” “run-time’s,” “run-times,” “run-times,” and so on. This can be a very powerful feature and one that would be impossible to implement by using traditional T-SQL constructs.

Full-text indexes use IFilters to perform the internal word breaking, stemming, and other grammatical work. Some default IFilters are installed (XML, HTML, and Office 2007), and additional IFilters can be installed manually, such as those for Office 2010 and Adobe products.

> **MORE INFO** FULL-TEXT SEARCH VS. SEMANTIC SEARCH
> 
> You can learn more about semantic search at http://msdn.microsoft.com/en-us/library/gg492075.aspx. System catalog views for full-text and semantic search can be found at http://msdn.microsoft.com/en-us/library/cc280702.aspx.