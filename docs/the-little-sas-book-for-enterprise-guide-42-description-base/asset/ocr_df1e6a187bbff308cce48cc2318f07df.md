# ## 1.7 SAS Data Tables

SAS Enterprise Guide can read and write many kinds of data files (see Chapter 2 for more on this topic), but for most purposes, you will want to have your data in a special form called a SAS data table. When you open a SAS data table, it is displayed in the workspace in a Data Grid. The following Data Grid shows the Tours data table that was created in Tutorial A. A new tour has been added for the volcano Lassen.

![](bbox=[0.259, 0.245, 0.8, 0.445])

**Terminology** In SAS Enterprise Guide, rows are also called observations, columns are also called variables, and data tables are also called data sets. SAS Enterprise Guide uses all these terms. Some tasks use the term columns and others refer to variables, depending on the context.

**Data types and data groups** In SAS Enterprise Guide, there are two basic types of data: numeric and character. Numeric data are divided into four data groups: numeric, currency, time, and date. For each of these, SAS Enterprise Guide has special tools: informats for reading that type of data, functions for manipulating that type of data, and formats for displaying that type of data. SAS Enterprise Guide uses a different icon to identify each kind of data.

+   - Character data may contain numerals, letters, or special characters (such as $ and !) and can be up to 32,767 characters long. Character data are represented by a red pyramid with the letter A on it.
+   - Currency data are numeric values for money and are represented by a picture of the dollar, euro, and yen symbols.
+   - Date data are numeric values equal to the number of days since January 1, 1960. The table below lists four dates, and their corresponding SAS date and formatted values:

| Date | SAS date value | MMDDYY10. formatted value |
| --- | --- | --- |
| January 1, 1959 | -365 | 01/01/1959 |
| January 1, 1960 | 0 | 01/01/1960 |
| January 1, 1961 | 366 | 01/01/1961 |
| January 1, 2010 | 18263 | 01/01/2010 |