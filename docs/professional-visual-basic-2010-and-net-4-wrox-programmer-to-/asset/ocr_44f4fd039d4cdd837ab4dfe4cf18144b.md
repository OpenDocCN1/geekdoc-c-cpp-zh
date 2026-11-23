```
before remaining properties
' editAuthor.EntityState.ToString())
Console.WriteLine("Author state after edit: {0}",
    editAuthor.EntityState.ToString())
' submit all changes setting EntityState to unchanged
Dim recs As Integer = db.SaveChanges(SaveOptions.AcceptAllChangesAfterSave)
Console.WriteLine("{0} records changed", recs)
' alternatively, you could call
db.AcceptAllChanges()
' after SubmitChanges
Console.WriteLine("Author state after save: {0}",
    editAuthor.EntityState.ToString())

Code snippet from SimpleEF
```

The output of this routine should be as follows:

Author state after edit: Modified
2 records changed

Author state after save: Unchanged

The update process operates within a single transaction, so if any of the changes fail, the entire SaveChanges will fail.

# MAPPING OBJECTS TO ENTITIES

Once you have completed the Entity Data Model wizard, you have a basic Entity Framework model that enables you to query your database. As you have seen, this gives you basically everything that is available with LINQ to SQL. However, you have definitely not seen all the benefits of using the Entity Framework. Exploring these benefits involves improving the conceptual model to better map to the desired structure.

# Simple Mapping

The mapping created above left you with a very thin layer over the database. Each of the generated properties were identical to the field names, and the field names in the pubs database are not exactly “friendly.” Changing these to create more “Visual Basic-like” property names is a simple matter.

Select the author table in the model and open the Mapping Details pane of Visual Studio. If it is closed, you can open it by selecting View ➤ Other Windows ➤ Entity Data Model Mapping Details.

As shown in the Mapping Details pane in Figure 11-10, the author object maps to the authors table, and each property maps to the field with the same name. By changing the Name property for each field in the Properties pane, you can create a mapping that better explains what some of the fields represent.

![](bbox=[0.1, 0.71, 0.75, 0.88])