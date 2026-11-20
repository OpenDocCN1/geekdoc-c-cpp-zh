```
//constructor for initializing fields
public customer(string fname,
string lname)
{
    Name= fname + " " + lname;
}
//method for displaying customer records
public void AppendData()
{
    Console.WriteLine(Name);
}
//Entry point
static void Main(string[] args)
{
    // object instantiation
    customer obj = new
    customer("Barack", "Obama");
    //Method calling
    obj.AppendData();
}
}
}
```

Once a new statement is implemented, the default con-
structor is called.

# Static Constructor

You create a static constructor to initialize static fields.
Static constructors are not called with the new statement
at the same time. They are called when the class is first