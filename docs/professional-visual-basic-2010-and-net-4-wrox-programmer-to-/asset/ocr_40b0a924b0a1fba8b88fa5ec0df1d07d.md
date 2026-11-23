| TABLE | FIELD | DATA TYPE |
|---|---|---|
| Contact | ContactID | int, identity |
| | FirstName | varchar (50) |
| | LastName | varchar (50) |
| ContactAdditionalInfo | ContactID | int |
| | FavoriteColor | varchar (50) |
| | Quest | varchar (255) |

Create a new Entity Data Model (called ContactModel) and drag the two tables over. Copy the two additional properties from the ContactAdditionalInfo table and paste them into the Contact table.

Now you will need to set up the mapping for the combined entity. In the Mapping Details pane, click the space next to Add a table or view and select the ContactAdditionalInfo table. It should automatically select the correct fields, but you may have to select them manually. Once you have done this, you can delete the ContactAdditionalInfo entity from the model (see Figure 11-18).

![](bbox=[0.14, 0.36, 0.74, 0.57])

FIGURE 11-18

The final mapping should appear as shown in Figure 11-19.

Once this mapping is complete, you can treat the entity as though it were a single object, and the Entity Framework will handle the database. Add a few entries to the two tables, making sure that some (not necessarily all) of the records in the ContactAdditionalInfo table have values:

```
```vb
Dim ctx As New ContactEntities
Dim faves = From c In ctx.Contacts
    Where c.ContactColor IsNot Nothing
    Order By c.LastName
    Select New With {.Name = c.FirstName & " " & c.LastName,
        .Color = c.FavoriteColor}

For Each fav In faves
    Console.WriteLine("{0} likes {1}", fav.Name, fav.Color)
Next
```
```

![](bbox=[0.8, 0.61, 0.93, 0.73])

FIGURE 11-19

Code snippet from SimpleEF

Here the contacts are queried based on one of the properties that actually resides in the secondary table. However, from this code you wouldn't know that, thinking instead that it was a single table. In addition, notice that you again create a simple projection for the display of the data.