```
XElement Faculty Faculties = new XElement("Faculties",
    from f in db.Faculties
    where f.faculty_id == "B**"
    select new XElement("Faculty",
        new XAttribute("faculty_name", f.faculty_name),
        new XElement("Office", f.office),
        new XElement("Title", f.title),
        new XElement("Phone", f.phone),
        new XElement("Email", f.email)));
Console.WriteLine(Faculty Faculties);
```

Figure 4.65 Sample code to perform the query using mixing XML.

```
facultyUpdates>
    <facultyUpdate>
        <faculty_id>D59990</faculty_id>
        <phone>750-555-0103</phone>
    </facultyUpdate>
    <facultyUpdate>
        <faculty_id>E23456</faculty_id>
        <phone>750-555-0143</phone>
    </facultyUpdate>
</facultyUpdates>
```

Figure 4.66 Sample XML..

within a single query. This section provides a simple example of two common scenarios that mix relational data with XML, using our CSE_DEPT sample database.

# Reading from a Database to XML

Figure 4.65 shows a simple example of reading from the CSE_DEPT database (using LINQ to SQL) to retrieve the faculties from the Faculty table, and then transforming them into XML.

# Reading XML and Updating a Database

You can also read XML and put that information into a database. For this example, assume that you are getting a set of faculty member updates in XML format. For simplicity, the update records contain only the phone number changes.

First, let's create a sample XML, which is shown in Figure 4.66.

To accomplish this update, you query for each FacultyUpdate element and call the database to get the corresponding Faculty record. Then, you update the Faculty column with the new phone number. A piece of sample code to fulfill this functionality is shown in Figure 4.67.

At this point, we have finished the discussion about the LINQ to XML. Next we will have a closer look at the C# 3.0 language enhancement for LINQ.

# 4.9 C# 3.0 LANGUAGE ENHANCEMENT FOR LINQ

C# 3.0 introduces several language extensions that build on C# 2.0 to support the creation and use of higher order, functional style class libraries. The extensions enable construc-