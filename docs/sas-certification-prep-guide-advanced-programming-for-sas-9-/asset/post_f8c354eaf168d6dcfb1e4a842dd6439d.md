
## Accessing Observations Directly in a Compressed Data Set

By default, the DATA step processes observations in a SAS data set sequentially. However, sometimes you might want to access observations directly rather than sequentially because doing so can conserve resources such as CPU time, I/O, and real time. You can use the POINT= option in the MODIFY or SET statement to access observations directly rather than sequentially. You can review information about the POINT= option in “Creating Samples and Indexes” on page 470. You can also use the FSEDIT procedure to access observations directly.

Allowing direct access to observations in a compressed data set increases the CPU time that is required for creating or updating the data set. You can set an option that does not allow direct access for compressed data sets. If it is not important for you to be able to point directly to an observation by number within a compressed data set, it is a good idea to disallow direct access in order to improve the efficiency of creating and updating data set. Look at how to disallow direct access to observations in a compressed data set.

### The POINTOBS= Data Set Option

When you are working with compressed data sets, you use the POINTOBS= data set option to control whether observations can be processed with direct access (by observation number) rather than with sequential access only.

```
General form, POINTOBS= data set option:
DATA SAS-data-set (POINTOBS= YES | NO);
```

- where
- SAS-data-set
  specifies the data set that you want to compress.
- YES
  is the default setting, which allows random access to the data set.
- NO
  does not allow random access to the data set.

Note: In order to use the POINTOBS= data set option, the COMPRESS= option must have a value of YES, CHAR, or BINARY for the SAS-data-set that is specified.

Allowing random access to a data set does not affect the efficiency of retrieving information from a data set, but it does increase the CPU usage by approximately 10% when you create or update a compressed data set. That is, allowing random access reduces the efficiency of writing to a compressed data set but does not affect the efficiency of reading from a compressed data set. Therefore, if you do not need to access data by observation number, then by specifying POINTOBS=NO, you can improve performance by approximately 10% when creating a compressed data set and when updating or adding observations to it.

### Example

The following program creates a data set named Company.Customer_Compressed from the Company.Customer data set and ensures that random access to the compressed data set is not allowed.

```
data company.customer_compressed (compress=yes pointobs=no);
set company.customer;
run;
```

Now look at an option that enables you to further reduce the data storage space that is required for your compressed data sets.

### The REUSE= System Option and the REUSE= Data Set Option

In a compressed data set, SAS appends new observations to the end of the data set by default. If you delete an observation within the data set, empty disk space remains in its place. However, it is possible to track and reuse free space within the data set when you delete or update observations. By reusing space within a data set, you can conserve data storage space.

The REUSE= system option and the REUSE= data set option specify whether SAS reuses space when observations are added to a compressed data set. If you set the REUSE= data set option to YES in a DATA statement, SAS tracks and reuses space in the compressed data set that is created in that DATA step. If you set the REUSE= system option to YES, SAS tracks and reuses free space in all compressed data sets that are created for the remainder of the current SAS session.

General form, REUSE= system option:

```
OPTIONS REUSE= NO | YES;
```

where

- NO is the default setting, which specifies that SAS does not track unused space in the compressed data set.
- YES specifies that SAS tracks free space and reuses it whenever observations are added to an existing compressed data set.

General form, REUSE= data set option:

```
DATA SAS-data-set (COMPRESS=YES REUSE=NO | YES);
```

where

SAS-data-set specifies the data set that you want to compress.

- NO is the default setting, which specifies that SAS does not track unused space in the compressed data set.
- YES specifies that SAS tracks free space and reuses it whenever observations are added to an existing compressed data set.

Note: The REUSE= data set option overrides the REUSE= system option.

If the REUSE= option is set to YES, observations that are added to the SAS data set are inserted wherever enough free space exists, instead of at the end of the SAS data set.

Specifying NO for the REUSE= option results in less efficient usage of space if you delete or update many observations in a SAS data set because there will be unused space within the data set. With the REUSE= option set to NO, the APPEND procedure, the FSEDIT procedure, and other procedures that add observations to the SAS data set add observations to the end of the data set, as they do for uncompressed data sets.

You cannot change the REUSE= attribute of a compressed data set after it is created. This means that space is tracked and reused in the compressed SAS data set according to the value of the REUSE= option that was specified when the SAS data set was created, not when you add and delete observations. Also, you should be aware that even with the REUSE= option set to YES, the APPEND procedure will add observations to the end of the data set.

CAUTION:
Specifying YES as the value for the REUSE= option causes the POINTOBS= option to have a value of NO even if you specify YES as the value for POINTOBS=. The insertion of a new observation into unused space (rather than at the end of the data set) and the use of direct access are not compatible.

### Example

The following program creates a compressed data set named Company.Customer_Compressed from the Company.Customer data set. Because the REUSE= option is set to YES, SAS will track and reuse any empty space within the compressed data set.

```
data company.customer_compressed (compress=yes reuse=yes);
   set company.customer;
run;
```

### How SAS Compresses Data

Look at how SAS compresses data. A fictional data set named Roster is described in the table below.

| Variable | Type | Length |
|---|---|---|
| LastName | Character | 20 |
| FirstName | Character | 15 |

In uncompressed form, each observation in Roster uses a total of 35 bytes to store these two variables: 20 bytes for the first variable, LastName, and 15 bytes for the second variable, FirstName. The image below illustrates the storage of the first observation in the uncompressed version of Roster.

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_763_0.png)

Suppose that you use the CHAR setting for the COMPRESS= option to compress Roster. In compressed form, the repeated blanks are removed from each value. The first observation from Roster uses a total of only 13 bytes: 7 for the first variable, LastName, and 6 for the second variable, FirstName. The image below illustrates the storage of the first observation in the compressed version of Roster.

```
LastName   FirstName
01 02      08 09 13
@A D A M S #@B I L L #
```

The @ indicates the number of uncompressed characters that follow. The # indicates the number of blanks repeated at this point in the observation. Only a SAS engine can access these bytes. You cannot print or manipulate them.

Ross Data Compression (COMPRESS=BINARY) uses both run-length encoding and sliding window compression. Suppose a SAS data set has these variables:

| Name | Type | Length |
|---|---|---|
| Answer1 | Num | 8 |
| Answer2 | Num | 8 |
| ... | | |
| Answer200 | Num | 8 |

In uncompressed form, the SAS data file resembles this:

```
1 2 3 4 5 6 7 8 9
@ +/1 1 # @ +/1 2 # $
```

The @ symbol indicates how many uncompressed characters follow. In the file, +/1 is the sign and exponent. The # indicates the number of binary zeros that were removed. The $ represents how many times these values are repeated.

Note: Remember that in a compressed data set, observations might not all have the same length, because the length of an observation depends on the length of each value in the observation.

## Comparative Example: Creating and Reading Compressed Data Files

### Overview

Suppose you want to create two SAS data sets from data that is stored in two raw data files. The raw data file that is referenced by the fileref flat1 contains numeric data about customer orders for a retail company; you want to create a SAS data set named Retail.Orders from this raw data file. The raw data file that is referenced by the fileref flat2 contains character data about customers for a retail company; you want to create a SAS data set named Retail.Customers from this raw data file.

In both cases, you can use the DATA step to create either an uncompressed data file or a compressed data file. Furthermore, you can use either binary or character compression in either case. That is, you can use the following techniques:

- 1. Numeric Data, No Compression
- 2. Numeric Data, BINARY Compression
- 3. Numeric Data, CHAR Compression
