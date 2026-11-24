The following code example shows the IPerson interface implemented implicitly.

```
class Person : IPerson
{
    public string Name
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

    public int Age
    {
        get { throw new NotImplementedException(); }
    }
    public DateTime DateOfBirth
    {
        set { throw new NotImplementedException(); }
    }
}
```

The following code example shows the IPerson interface implemented explicitly.

```
class Person : IPerson
{
    string IPerson.Name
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

    int IPerson.Age
    {
        get { throw new NotImplementedException(); }
    }
    DateTime IPerson.DateOfBirth
```