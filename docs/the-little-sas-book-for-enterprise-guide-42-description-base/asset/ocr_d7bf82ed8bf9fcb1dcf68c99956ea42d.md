You will rarely see unformatted SAS date values in SAS Enterprise Guide. However, because dates are numeric, you can use them in arithmetic expressions to find, for example, the number of days between two dates. Datetime values are included in this data group, and are the number of seconds since January 1, 1960. Date data are represented by a picture of a calendar.

![](bbox=[0.223, 0.218, 0.253, 0.247])

Time data are numeric values equal to the number of seconds since midnight. Time data are represented by a picture of a clock.

![](bbox=[0.223, 0.295, 0.253, 0.323])

Other numeric data, that are not dates, times, or currency, are simply called numeric. They may contain numerals, decimal places (.), plus signs (+), minus signs (-), and E for scientific notation. Numeric data are represented by a blue ball with the numbers 1, 2, and 3 on it.

**Numeric versus character**  If the values of a column contain letters or special characters, they must be character data. However, if the values contain only numerals, then they may be either numeric or character. You should base your decision on how you will use the data. Sometimes data that consist solely of numerals make more sense as character data than as numeric. Zip codes, for example, are made up of numerals, but it just doesn't make sense to add or subtract zip codes. Such values work better as character data.

**Column names**  Column names in SAS Enterprise Guide may be up to 32 characters in length, and can begin with or contain any character, including blanks.

**Moving data between SAS Enterprise Guide and Base SAS**  Any data created in SAS Enterprise Guide can be used in Base SAS, but the default rules for naming variables are different. Base SAS uses the VALIDVARNAME=V7 SAS system option, while SAS Enterprise Guide uses VALIDVARNAME=ANY. For the sake of compatibility, you may want to follow these rules when naming columns: choose column names that are 32 characters or fewer in length, start with a letter or underscore, and contain only letters, numerals, and underscores.

**Missing data**  Sometimes, despite your best efforts, your data may be incomplete. The value of a particular column may be missing for some rows. In those cases, missing character data are represented by blanks, and missing numeric data are represented by a single period (.). In the preceding Data Grid, the value of Price is missing for the tour of Lassen, and its place is marked by a period. The value of Difficulty is missing for the same tour and is left blank.

**Documentation stored in SAS data tables**  In addition to your actual data, SAS data tables contain information about the data table, such as its name, the date that you created it, and the version of SAS you used to create it. SAS also stores information about each column in the data table, including its name, type, and length. This information is sometimes called the descriptor portion of the data table, and it makes SAS data tables self-documenting. This information is what you see in the Properties windows for data tables and columns. These Properties windows are described in more detail in the next two sections.