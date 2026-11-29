```
public static void LINQInsert(CSE_DEPTDataContext db)
{
    // Create the new Faculty object.
    Faculty newFaculty = new Faculty();
    newFaculty.faculty_id = "D199867";
    newFaculty.faculty_name = "Department Winner";
    newFaculty.title = "Department Chair";
    newFaculty.office = "MTC-333";
    newFaculty.phone = "750-330-1255";
    newFaculty.level = "Professor of Hawaii";
    newFaculty.email = "dwinner@college.edu";

    // Add the faculty to the Faculty table.
    db.Faculties.InsertOnSubmit(newFaculty);

    // Delete the new inserted faculty member.
    Query back the new inserted faculty member
    Faculty fi = db.Faculties.Where(f => f.faculty_id == "D199867").First();
    Console.WriteLine("{0}{1}{2}{3}{4}{5}{6}{7}", f.faculty_name, fi.title,
    f.faculty_id, fi.phone, fi.college, fi.email);

    // Reset the database by deleting the new inserted faculty
    db.Faculties.DeleteOnSubmit(newFaculty);
    db.SubmitChanges();
}
```

Figure 4.46 Coding for the LINQInsert method.

D. The InsertOnSubmit() method is executed to add this new object into the Faculty entity object (Faculty data table). One point to be noted is that this new record can be exactly added into the Faculty table only after the next method SubmitChanges() is executed.

E. The method SubmitChanges() is executed to insert this new record into the database.

F. These two lines of code are used to retrieve back and display the new inserted record to confirm our data insertion operation. Two SQO methods, Where() and First(), and a Lambda operator => are used in this query. Do not worry about the Lambda operator at this moment, and we will provide a very detailed discussion for this topic in Section 4.9.

G. To make our database clean, we need to delete this new inserted record from our database after this insertion is successful.

H. The new inserted record is deleted after the method SubmitChanges() is executed.

Next let's take care of the data updating query.

# 4.6.2.3 Data Updating Query

Basically, to perform a data updating operation, the following operation sequence should be followed:

+   1. Child table: delete records.
+   2. Parent table: insert, update, and delete records.
+   3. Child table: insert and update records.

For our sample database CSE_DEPT, all five tables are related with different primary keys and foreign keys. For example, among the Login, Faculty, and Course tables, the faculty_id is a primary key in the Faculty table, but a foreign key in both LogIn and the Course tables. In order to update or delete data from any of those tables, one needs to