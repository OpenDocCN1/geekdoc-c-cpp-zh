![](bbox=[0.102, 0.102, 0.731, 0.492])

Figure 2.43 Opened Object Browser window.

name, pass_word, faculty_id, and student_id. The data type for all columns is VARCHAR2(15) since this data type is flexible and it can contain varying-length characters. The upper bound of the length is 15, which is determined by the number you entered in the Scale box, and it means that each column can contain up to 15 characters. Since the user_name is selected as the primary key for this table, check the Not Null checkbox next to this column to indicate that this column cannot contain a blank value. Your finished first step is shown in Figure 2.44.

Click on the Next button to go to the next page to assign the primary key for this table, which is shown in Figure 2.45.

To assign a primary key to our new LogIn table, select the Not Populated from the Primary key selection list because we don't want to use any Sequence object to assign any sequence to our primary key. The Sequence object in Oracle is used to automatically create a sequence of numeric numbers for the primary key. In our case, our primary key is a string and therefore we cannot use this object. Keep the Primary Key Name, LOGIN_PK, unchanged and select the USER_NAME(VARCHAR2) from the Primary key box. In this way, we select the user_name as the primary key for this table. Since we do not have any Composite Primary Key for this table, just keep this box unchanged. Your finished second step should match the one shown in Figure 2.45. Click on the Next button to continue to the next page—Set the foreign key page.

Since we have not created any other tables, we cannot select our foreign key for this LogIn table right now. We leave this job to be handled later. Click on the Next button