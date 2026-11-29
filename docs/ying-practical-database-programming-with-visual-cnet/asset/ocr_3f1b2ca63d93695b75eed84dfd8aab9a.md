![](bbox=[0.103, 0.098, 0.545, 0.362])

**Figure 2.20** Edit Relationships dialog box.

To set this relationship between these two tables, click faculty_id from the Faculty table and drag to the faculty_id in the Login table. The Edit Relationships dialog box is displayed, which is shown in Figure 2.20.

Select the Enforce Referential Integrity checkbox to set up this reference integrity between these two fields. Also check the following two checkboxes:

+   - Cascade Update Related Fields
+   - Cascade Delete Related Records

The purpose of checking these two checkboxes is that all fields or records in the cascaded or child tables will be updated or deleted when the related fields or records in the parent tables are updated or deleted. This will greatly simplify the updating and deleting operations for a given relational database that contains a lot of related tables. Refer to Chapters 6 and 7 for more detailed discussions about the data updating and deleting actions.

Click on the Create button to create this relationship. In a similar way, you can create all other relationships between these five tables. One point you need to remember when you perform this dragging operation is to always start this drag from the primary key in the parent table and end it with the foreign key in the child table. As shown in Figure 2.20, the table located in the left of the Edit Relationships dialog is considered as the parent table, and the right of this dialog is the child table. Therefore, the faculty_id on the left is the primary key, and the faculty_id on the right is the foreign key, respectively.

The finished relationships dialog should match the one shown in Figure 2.21.

A completed Microsoft Access 2007 database file **CSE_DEPTLaccdb** can be found in a folder **Access** located at the accompanying ftp site (see Chapter 1). Refer to Appendix F if you want to use this sample database in your applications.