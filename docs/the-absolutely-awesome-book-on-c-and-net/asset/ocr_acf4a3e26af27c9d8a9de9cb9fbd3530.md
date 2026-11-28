```
}
set
{
    grades[course] = value;
}
```

The conversion to the expression syntax is also similar:

```
private Dictionary<string, int?> grades = new
    Dictionary<string, int?>();
public int? this[string course]
{
    get => grades.ContainsKey(course) ? grades[course] : null;
    set => grades[course] = value;
}
```

This time the ternary operator is used instead of the if statement in the getter.

+   - Constructors will often only assign parameter values to corresponding properties:

```
public Student(string name, string surname, int age)
{
    Name = name;
    Surname = surname;
    Age = age;
}
```

To convert multiple assignments into a single expression, the tuple feature from C# 7.0 must be used:

```
public Student(string name, string surname, int age) => (Name,
    Surname, Age) = (name, surname, age);
```

The deconstruction syntax above specifies that each parameter from the tuple on the right will be assigned to the property at the same position in the tuple on the left.

+   - Finalizers also support the expression-bodied syntax. When they are implemented