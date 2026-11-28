```
public bool FirstNameIsJohn(Person p)
{
    return p.FirstName == "John";
}
```

```
public string PersonLastName(Person p)
{
    return p.LastName;
}
```

```
public string StringToLower(string s)
{
    return s.ToLower();
}
```

```
var result = persons
.Where(FirstNameIsJohn)
.Select(PersonLastName)
.OrderBy(StringToLower)
.ToList();
```

When function arguments are as simple as in our case, the code will usually be easier to comprehend with inline lambda expressions instead of separate functions. However, as the implemented logic becomes more complex and reusable, having them defined as standalone functions starts to make more sense.