object's change state. As Table 7.2 shows, these changes in state are not as straightforward as one might first expect.

Moot objects are objects that exist neither in the application nor the host database; they result from a new object being deleted before the application pushes changes to the database, as in “the user changed her mind.” Data from Moot objects is never passed to the host. Deleted objects exist in the database but not in the application. They result in a DELETE statement being passed to the database during synchronization.

A New object is one that exists in the application but not on the host. It results in an INSERT statement being passed to the database. Therefore, modifying a New object does not make it an Updated object; it remains a New object. An Updated object is one that is out of sync with the database, and it results in an UPDATE statement being passed to the database.

The state names are our own and are similar to those used by the DataRow class. They are defined in the application as a set of enumerated values:

```
[Flags()]
public enum ObjectState
{
    Unchanged = 1,
    New = 2,
    Updated = 4,
    Active = 7, // Unchanged, New, or Updated.
    Deleted = 8,
    Moot = 16,
    NotActive = 24 // Deleted or Moot.
}
```

To help determine which objects are active or inactive, we wrote a trivial routine to examine an ObjectState value and determine whether it is Active or NotActive:

```
internal static bool IsActive(ObjectState state)
{
    return (state & ObjectState.Active) != 0;
}
```

Since change in an object’s state is, in part, tied to changing its property values, we will begin our examination of our business object code with properties.