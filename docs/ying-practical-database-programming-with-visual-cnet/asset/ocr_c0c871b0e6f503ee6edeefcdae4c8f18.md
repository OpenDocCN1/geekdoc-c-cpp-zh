![](bbox=[0.18, 0.1, 0.82, 0.6])

Figure 2.58 Completed StudentCourse table.

# ## 2.11.3.1 Create Constraints Between Login and Faculty Tables

Now let's create the constraints between the Login and the Faculty tables by using a foreign key. Create a foreign key for the Login table and connect it to the primary key in the Faculty table. The faculty_id is a foreign key in the Login table but it is a primary key in the Faculty table. A one-to-many relationship exists between the faculty_id in the Faculty table and the faculty_id in the Login table.

Log on the Oracle Database 10g XE using the customer user name, CSE_DEPT, and the customer database password, and then open the home page of the Oracle Database 10g XE. Click on the Object Browser icon and select Browse|Table to list all tables. Select the Login table from the left pane to open it, click the Constraints tab and then click the Create button that is the first button in the second row. Enter LOGIN_FACULTY_FK into the Constraint Name box, and select the Foreign Key from the Constraint Type box, which is shown in Figure 2.59. Click the On Delete Cascade checkbox. Then select the FACULTY_ID from the Login table as the foreign key column. Select the FACULTY