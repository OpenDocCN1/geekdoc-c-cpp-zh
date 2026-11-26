sorting the data file. Therefore, using an index for a BY statement is generally for convenience, not for performance.

# Accessing Data Sequentially

When accessing observations sequentially, SAS must search through all observations in the order in which they are stored in the data file.

# Example

Suppose you want to create a new data set, Company.D02jul2000, that contains a subset of observations from the data set Company.Dates. The following DATA step uses a WHERE statement to select all observations in which the value of Date_ID is 02JUL2000:

```
data company.d02jul2000;
   set company.dates;
   where date_id='02JUL2000'd;
run;
```

The data set Company.Dates does not have an index defined on the variable Date_ID, so SAS must use sequential access to process the WHERE statement.

> Note: If the data set company.dates has been sorted by date_id, SAS searches the data sequentially until the WHERE criterion (date_id='02JUL2000'd) has been satisfied.

# Accessing Data Directly

When using an index for WHERE processing, SAS goes straight to each observation that contains the value without having to read every observation in the data set.

# Example

Suppose you have defined an index on the variable Date_ID in the Company.Dates data set. This time, when you submit the following DATA step, SAS uses the index to process the WHERE statement:

```
data company.d02jul2000;
   set company.dates;
   where date_id='02JUL2000'd;
run;
```

The process of retrieving data via an index (direct access) is more complicated than sequentially processing data, so direct access requires more CPU time per observation retrieved than sequential access. However, for a small subset, using an index can decrease the number of pages that SAS has to load into input buffers, which reduces the number of I/O operations.

> Note: When the values in the data set are sorted in the order in which they occur in the index, the qualified observations are adjacent to each other. In this situation, SAS loads fewer pages into the input buffer than if the data is randomly distributed throughout the data set. Therefore, fewer I/O operations are required when the data set is sorted. However, there is a greater chance that SAS will need to load the same page of data multiple times, and that more I/O operations will be required, when the