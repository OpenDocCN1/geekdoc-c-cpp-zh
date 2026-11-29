follow the sequence above. As a case of updating or deleting a record against the database, the following data operations need to be performed:

+   1. Remove or delete those records that are foreign key but related to the primary key in the parent table from the child tables, such as Login and Course tables, respectively.
+   2. Update or delete those records that are primary keys from the parent table, such as Faculty table.
+   3. Finally the updated record can be inserted into the child tables such as Login and Course tables for the data updating operation. There are no data actions for the data deleting operations for the child tables.

It would be terribly complicated if we try to update or delete a completed record (including update or delete the primary key) for an existing data in our sample database because of the relationships between the parent and child tables. We will provide a detailed discussion about the data updating and deleting queries on a relational database in Chapter 7. In this section, to make it simple, we only show users how to update a single entity class's property (a single column in a data table).

The following example code shows how to update the faculty_name column from the Faculty table. Create a new method LINQUpdate() in this project and enter the code shown in Figure 4.47 into this method.

Let's take a closer look at this piece of code to see how it works.

+   A. A selection query is executed using the SQO methods with the faculty_id as the query criterion. The First() method is used to return only the first matched record. It does not matter for our application since we have only one record that is associated with this specified faculty_id.
+   B. Before the data updating query can be performed, the original record with the faculty_name is displayed.
+   C. Update the faculty_name column to "New Faculty".
+   D. This updating is officially effective after this SubmitChanges() method is executed.

```
```csharp
public static void LINQUpdate(CSE_DEPTDataContext db)
{
    Faculty fi = db.Faculties.Where("=> > faculty_id = = "787880").First();
    // Display the existing faculty information
    Console.WriteLine("Before the Faculty table is updated....\n");
    Console.WriteLine("{0}{1}{2}{3}{4}{5}{6}{7}\n", fi.faculty_id, fi.faculty_name, fi.title,
        fi.office, fi.f_phone, fi.college, fi.email);
    // Change the faculty name.
    fi.faculty_name = "New Faculty";
    db.SubmitChanges();
    Console.WriteLine("After the Faculty table is updated....\n");
    Console.WriteLine("{0}{1}{2}{3}{4}{5}{6}{7}\n", fi.faculty_id, fi.faculty_name, fi.title,
        fi.office, fi.f_phone, fi.college, fi.email);
    // Recover the original column for the faculty table
    fi.faculty_name = "Qing Bai";
    db.SubmitChanges();
}
```
```

Figure 4.47 Coding for the LINQUpdate method.