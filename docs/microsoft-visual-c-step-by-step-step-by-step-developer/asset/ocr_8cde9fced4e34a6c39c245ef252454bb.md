```
get { ... }
set { ... }
}
... 
}
```

If you implement the `indexer` in a class, you can declare the indexer implementations as virtual. This allows further derived classes to override the get and set accessors, such as in the following:

```
class RawInt : IRawInt
{
    ...
    public virtual bool this [ int index ]
    {
        get { ... }
        set { ... }
    }
    ...
}
```

You can also choose to implement an indexer by using the explicit interface implementation syntax covered in Chapter 13, “Creating interfaces and defining abstract classes.” An explicit implementation of an indexer is nonpublic and nonvirtual (and so cannot be overridden), as shown in this example:

```
struct RawInt : IRawInt
{
    ...
    bool IRawInt.this [ int index ]
    {
        get { ... }
        set { ... }
    }
    ...
}
```

# Using indexers in a Windows application

In the following exercise, you’ll examine a simple phone book application and complete its implementation. You’ll write two indexers in the PhoneBook class: one that accepts a Name parameter and returns a PhoneNumber object, and another that accepts a PhoneNumber parameter and returns a Name object. (The Name and PhoneNumber structures have already been written.) You’ll also need to call these indexers from the correct places in the program.

# To familiarize yourself with the application

+   1. Start Microsoft Visual Studio 2022, if it is not already running.
+   
+   2. Open the Indexers solution, which is located in the \Microsoft Press\VCSBS\Chapter 16\ Indexers folder in your Documents folder.

With this graphical application, a user can search for the telephone number for a contact and also find the name of a contact that matches a given telephone number.