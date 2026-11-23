Writing any changes to objects changes only the cached object; setting properties doesn't generate network traffic. You must use DirectoryEntry.CommitChanges() to flush the cache and to transfer any changed data to the server. To get the newly written data from the directory store, you can use DirectoryEntry.RefreshCache() to read the properties. Of course, if you change some properties without calling CommitChanges() and do a RefreshCache(), all your changes will be lost, because you read the values from the directory service again using RefreshCache().

It is possible to turn off this property cache by setting the DirectoryEntry.UsePropertyCache property to false. However, unless you are debugging your code, it's better not to turn off the cache because of the extra round trips to the server that will be generated.

# Creating New Objects

When you want to create new Active Directory objects — such as users, computers, printers, contacts, and so on — you can do this programmatically with the DirectoryEntries class.

To add new objects to the directory, first you have to bind to a container object, such as an organizational unit, where new objects can be inserted — you cannot use objects that are able to contain other objects. The following example uses the container object with the distinguished name CN=Users, DC=inkfracture, DC=local:

```
var de = new DirectoryEntry();
de.Path = "LDAP://mageellan/ChUsers, DC=cninnovation, DC=local";
code snippet DirectoryServiceSamples/Program.cs
```

You can get to the DirectoryEntries object with the Children property of a DirectoryEntry:

```
DirectoryEntries users = de.Children;
```

The class DirectoryEntries offers methods to add, remove, and find objects in the collection. Here, a new user object is created. With the Add() method, the name of the object and a type name are required. You can get to the type names directly using ADSI Edit.

```
DirectoryEntry user = users.Add("CN=John Doe", "user");
```

The object now has the default property values. To assign specific property values, you can add properties with the Add() method of the Properties property. Of course, all of the properties must exist in the schema for the user object. If a specified property doesn't exist, you'll get a COMException: "The specified directory service attribute or value doesn't exist":

```
user.Properties["company"].Add("Some Company");
user.Properties["department"].Add("Sales");
user.Properties["employeeID"].Add("4711");
user.Properties["name"].Add("John Doe");
user.Properties["msNPAllowDialin"].Add("true"); // true
user.Properties["givenName"].Add("John");
user.Properties["sn"].Add("Doe");
user.Properties["userPrincipalName"].Add("jdoe@cninnovation.local");
user.Properties["userPassword"].Add("someSecret");
```

Finally, to write the data to Active Directory, you must flush the cache:

```
user.CommitChanges();
```

# Updating Directory Entries

Objects in the Active Directory service can be updated as easily as they can be read. After reading the object, you can change the values. To remove all values of a single property, you can call the method PropertyValueCollection.Clear(). You can add new values to a property with Add() and RemoveAt() remove specific values from a property collection.

You can change a value simply by setting it to the specified value. The following example uses an indexer for PropertyValueCollection to set the mobile phone number to a new value. With the indexer a value