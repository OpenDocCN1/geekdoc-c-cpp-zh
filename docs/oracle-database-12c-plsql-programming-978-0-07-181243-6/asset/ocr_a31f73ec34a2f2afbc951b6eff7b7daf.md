Large objects (LOBs) are powerful data structures that let you store text, images, music, and video in the database. Oracle Database 11g dramatically changed the LOB landscape by reengineering how large objects work. Oracle Database 12c builds upon those changes by optimizing the engines that support LOBs. They're now faster and more secure (SecureFiles). You can now define Binary LOB (BLOB), Character LOB (CLOB), or National Character LOB (NCLOB) columns in SecureFiles when you create a table or alter it.

LOBs can hold up to a maximum of 8 to 128 terabytes, depending on how you configure your database's db_block_size parameter. Oracle Database 12c lets you set db_block_size to a value of 2KB to 32KB. The values are multiples of two—2KB, 4KB, 8KB, 16KB, and 32KB. The default value for db_block_size is 8KB. This formula sets the maximum size of large objects in an instance:

```
Maximum size = (4GB - 1) * db_block_size
```

You can find your database instance's maximum LOB size with a call to the dbms_lob package get_storage_limit function. You can store these LOBs in BLOB or CLOB variables or columns, or you can store them outside the database as BFILE (binary file) columns. BFILE columns actually store a locator that points to the physical location of an external file. The “Large Strings” section in Appendix B covers the storage syntax for LOBs. LOBs are stored in segments within the database, which are effectively rows in specialized tables.

Oracle Database 11g, Release 2, added new methods to the dbms_lob package to support SecureFiles. While this chapter focuses on LOB management, it limits the coverage of SecureFiles to only the new methods in the dbms_lob package. You can read more about SecureFiles by consulting the Oracle Database SecureFiles and Large Objects Developer's Guide 12c Release.

This chapter explains how to use PL/SQL to work with the different LOB data types. It covers these topics:

+   - Working with internally stored large object types
+   - Reading files into internally stored columns
+   - Working with binary files (BFILES)
+   - Understanding the dbms_lob package

The concepts governing how you use BLOB, CLOB, and NCLOB data types are very similar. That's why you'll examine how to work with internally stored large object types first. Then, you'll work with reading large files into internally stored CLOB and BLOB data types. CLOB and NCLOB data types are covered first since they let you focus on managing transactions with large blocks of text. The BLOB data type comes second because the concepts build on those presented for character large objects. BLOBs store binary documents, like Adobe PDF (Portable Document Format) files, images, and movies, inside the database. Access and displaying of the BLOB files is supplemented by using the PHP programming language to render images in web pages.

After your introduction to internally managed LOBs, you'll learn how to set up, configure, read, and maintain BFILE data types. They require more effort in some ways because the catalog only stores locator data, and you have to guarantee their physical presence in the file system. The dbms_lob package is discussed last because not all the functions are necessary to show how to use large objects. Each section builds on the former, but you should be able to use each section as a quick reference, too.