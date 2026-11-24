The name format of the key parameter can be changed at will through the OldValuesParameterFormatString property. For example, a value of '{0}' assigned to the property would make the following command acceptable:

```
UPDATE employees SET lastname=@lastname
WHERE employeeid=@employeeid
```

Setting the DataKeyNames property on the bound control (hold on, note that it's not a property on the data source control) is also the simplest way to configure a delete operation. For a delete operation, in fact, you don't need to specify a whole record with all its fields; the key is sufficient.

# Configuring Parameters at Runtime

When using ObjectDataSource with an ASP.NET made-to-measure control (for example, GridView), most of the time the binding is totally automatic and you don't have to deal with it. If you need it, though, there's a back door you can use to take control of the update process—the Updating event:

```
protected void Updating(object sender,
 ObjectDataSourceMethodEventArgs e)
{
 var emp = e.InputParameters[0] as Employee;
 if (emp == null) return;
 emp.LastName = "WhosThisGuy";
}
```

The event fires before the update operation climaxes. The InputParameters collection lists the parameters being passed to the update method. The collection is read-only, meaning that you can't add or delete elements. However, you can modify objects being transported, as the preceding code snippet demonstrates.

This technique is useful when, for whatever reasons, the ObjectDataSource control doesn't load all the data its method needs to perform the update. A similar approach can be taken for deletions and insertions as well.