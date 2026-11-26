![](bbox=[0.285, 0.078, 0.675, 0.34])

The main difference between SAS data files and SAS data views is where the data values are stored. A SAS data file contains the data values, and a SAS data view does not contain the values. Therefore, data views can be particularly useful if you are working with data values that change often.

Suppose you have a flat file that you read into a SAS data file. If the values in the flat file change, you need to update the data file in order to reflect those changes so that you access the correct values when you reference the data file. However, suppose you use a data view to access the values in your flat file instead of reading those values into a data file. You do not need to update the data view when the values in your flat file change, because each time you reference the view it will execute and access the most recent values in your flat file.

In most cases, you can use a SAS data view as if it were a SAS data file, although there are a few things to keep in mind when you are working with data views.

> Note: There are multiple types of SAS data views. This chapter discusses only DATA step views. To learn more about PROC SQL views, see “Creating and Managing Views Using PROC SQL” on page 260. For more information about SAS data views and SAS data files, see the SAS documentation.

Now look at DATA step views.

# DATA Step Views

A DATA step view contains a partially compiled DATA step program that can read data from a variety of sources, including

+   - raw data files
+   - SAS data files
+   - PROC SQL views
+   - SAS/ACCESS views
+   - DB2, ORACLE, or other DBMS data.

A DATA step view can be created only in a DATA step. A DATA step view cannot contain global statements, host-specific data set options, or most host-specific FILE and INFILE statements. Also, a DATA step view cannot be indexed or compressed.

You can use DATA step views to