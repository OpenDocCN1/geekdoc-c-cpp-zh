![](bbox=[0.106, 0.096, 0.812, 0.497])

Figure 2.51 Completed Login table.

length of the string depends on the number of real letters entered by the user. The data types for all columns are VARCHAR2 with one exception, which is the phone column that has a CHAR type with an upper bound of 12 letters since our phone numbers are composed of 10 digits, and we can extend this length to 12 with two dashes. For all other columns, the length varies with the different information, so the VARCHAR2 is selected for those columns.

The finished design view of your Faculty table is shown in Figure 2.52. You need to check the Not Null checkbox for the faculty_id column since we selected this column as the primary key for this table.

Click on the Next button to go to the next page to add the primary key for this table, which is shown in Figure 2.53.

Check the Not Populated from the primary key list since we don't want to use any Sequence object to automatically generate a sequence of numeric numbers as our primary key, and then select the FACULTY_ID(VARCHAR2) from the Primary Key textbox. In this way, the faculty_id column is selected as the primary key for this table. Keep the Composite Primary Key box untouched since we do not have that kind of key in this table, and click on the Next button to go to the next page.

Since we have not created all other tables to work as our reference tables for the foreign key, click on Next to continue, and we will do the foreign key for this table later. Click on the Finish button to go to the Confirm page. Finally click on the Create button to create this new Faculty table. Your completed columns in the Faculty table are shown in Figure 2.54.