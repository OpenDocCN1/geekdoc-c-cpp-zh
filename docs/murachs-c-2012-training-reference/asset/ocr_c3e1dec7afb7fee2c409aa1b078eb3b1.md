# An interface named IGenericPersistable<> that uses generics

```
interface IGenericPersistable<T>
{
    T Read(string id);
    bool Save(T obj);
    bool HasChanges
    {
        get;
        set;
    }
}
```

# A class that implements the IGenericPersistable<> interface

```
class Customer : IGenericPersistable<Customer>
{
    // other members

    public Customer Read(string id)
    {
        throw new NotImplementedException();
    }

    public bool Save(Customer obj)
    {
        throw new NotImplementedException();
    }

    public bool HasChanges
    {
        get
        {
            throw new NotImplementedException();
        }
        set
        {
            throw new NotImplementedException();
        }
    }
}
```

# Description

+   - When defining an interface, you can use generics, just as you do when defining a class that uses generics.
+   - When implementing a generic interface that you defined, you can specify the type argument, just as you do when implementing generic interfaces from the .NET Framework.