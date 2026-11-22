+   - DOUBLE (M, D)—A double-precision floating-point number that cannot be unsigned. You can define the display length (M) and the number of decimals (D). This is not required and will default to 16, 4, where 4 is the number of decimals. Decimal precision can go to 53 places for a DOUBLE. REAL is a synonym for DOUBLE.

+   - DECIMAL (M, D)—An unpacked fixed-point number used to specify exact precision. In unpacked decimals, each decimal corresponds to 1 byte. Defining the display length (M) and the number of decimals (D) is required. NUMERIC is a synonym for DECIMAL.

Of all the MySQL numeric data types, you will likely use some variation of INT most often, but be careful which you choose because you will run into problems if you define your fields to be smaller than you actually need. For example, if you define an ID field as an unsigned TINYINT, you cannot successfully insert that 256th record if ID is a primary key (and thus required).

# # Date and Time Types

MySQL has several data types available for storing dates and times, and in the past these data types were flexible in their input. In other words, you could enter dates that are not valid, such as February 30 (February has only 28 or 29 days, never 30). Also, you could store dates with missing information. For example, if you know that someone was born sometime in November 1980, you can use 1980-11-00, where 00 would have been for the day, if you knew it. However, in MySQL 5.7 and greater, the ALLOW_INVALID_DATES setting is not on by default. For more information please see the MySQL Manual entry at https://dev.mysql.com/doc/refman/5.7/en/sql-mode.html#sql_mode_allow_invalid_dates.

If you are using an older version of MySQL or one with ALLOW_INVALID_DATES turned on, the flexibility of MySQL's date and time types also means that the responsibility for date checking falls on the application developer (that would be you). In these scenarios, MySQL checks only two elements for validity: that month is between 0 and 12 and that the day is between 0 and 31. MySQL does not automatically verify that the 30th day of the second month (February 30) is a valid date. Therefore, any date validation you want to include in your application should happen in your PHP code before you even attempt to add a record with a bogus date into your database table.

The MySQL date and time data types are as follows:

+   - DATE—A date in YYYY-MM-DD format, between 1000-01-01 and 9999-12-31. For example, December 30, 1973 is stored as 1973-12-30.

+   - DATETIME—A date and time combination in YYYY-MM-DD HH:MM:SS format, between 1000-01-01 00:00:00 and 9999-12-31 23:59:59. For example, 3:30 in the afternoon on December 30, 1973 is stored as 1973-12-30 15:30:00.