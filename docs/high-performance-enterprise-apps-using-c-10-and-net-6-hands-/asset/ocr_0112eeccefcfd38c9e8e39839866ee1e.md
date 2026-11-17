can be created with immutable properties by using positional parameters or by using the standard property syntax, which is given as follows:

# Positional parameters example

```
public record Student(string FirstName, string LastName, int Age);
```

# Standard property syntax example

```
public record Student
{
    public string FirstName { get; init; }
    public string LastName { get; init; }
    public int Age { get; init; }
};
```

# Mutable property syntax example

```
public record Student
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public int Age { get; set; }
};
```

Keep in mind that although records can be mutable, as shown previous example, they are intended for use with immutable data models.

# Positional property definition syntax example

```
public record Student(string FirstName, string LastName, int Age);
public static void Main()
{
    Student student = new("Ockert", "du Preez", 43);
    Console.WriteLine(student);
    // output: Student{ FirstName = Ockert, LastName = du Preez, Age = 43 }
}
```

Positional parameters are used in the previous example to declare properties of a record and to initialize the values when an instance is created. For more