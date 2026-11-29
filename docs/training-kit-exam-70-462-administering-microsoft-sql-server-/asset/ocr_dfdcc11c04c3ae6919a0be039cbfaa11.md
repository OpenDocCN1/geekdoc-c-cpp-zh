to look up the row in the clustered index. Just as with any optimization, you must decide whether included columns are worth the additional maintenance that must occur when data in the table is modified.

# ## Filtered Indexes

Introduced in SQL Server 2008, filtered indexes can be used to reduce the size of a B-Tree. Consider a case in which you have a table of statuses. At any time, less than 5 percent of the statuses are pending. To process pending requests, you often want to select only those rows in which the status is pending. By adding a filtered index (essentially an index with a WHERE clause), you can once again limit the amount of data in the B-Tree. Rather than scanning millions of rows to search for pending statuses, you have to navigate only the filtered index to find those rows.

Filtered indexes are also useful in conjunction with another feature, known as sparse columns. In the case of sparse columns, you might have a table with 1,500 columns, but for each row, only 5 percent of the columns contain data. By creating a filtered index and specifying that the WHERE column IS NOT NULL, you create a B-Tree with only those rows that contain data.

# ## Primary XML and Secondary XML Indexes

The XML data type was introduced in SQL Server 2005 and enables the storage of XML documents or fragments in a table column. To provide reasonable performance when querying the XML data, you must create one or more XML indexes. If XML indexes are not created, the entire XML document must be loaded into an XML Document Object Model (DOM) and searched. By the proper application of XML indexes, you can avoid the overhead of creating an XML DOM for each row you examine. The four types of XML indexes and the data access patterns they support are discussed later in this lesson.

# ## Spatial Indexes

The GEOGRAPHY data type and GEOMETRY data type were introduced in SQL Server 2005 and represent coordinate-type data. A specialized index type known as a spatial index is important for good performance when querying spatial data. The process of creating spatial indexes is examined later in this lesson.

# ## Full-Text Indexes

Full-text indexes enable the efficient searching of text data, often by using words that occur near each other in the text, by specifying fuzzy search criteria, or even by requesting a word inflectionally generated from another word. For example, if you asked for “drive,” you would be returned “drives,” “drove,” “driving,” and “driven.”