+   • When consuming generic methods or classes with constrained parameter types, only types which fulfill the constraints of a generic type parameter can be used in its place.

+   • The code inside the generic method or class can use additional members on variables of the constrained generic parameter type which are contained in the types provided as its constraints. It can also take advantage of other features resulting from these constraints (e.g. having a parameterless constructor available for the type) which are covered later in the chapter.

Probably the most commonly used type constraint is a base type or interface that the type must extend or implement, respectively:

```
public interface IPerson
{
    string FirstName { get; set; }
    string LastName { get; set; }
    int Age { get; set; }
}
```

```
public static IEnumerable<T> SelectOfAgeGeneric<T>(IEnumerable<T> persons) where T: IPerson
{
    return persons.Where(person => person.Age > 18);
}
```

The code inside this generic method can access the Age property of the IPerson interface. Consequently, the consuming code is restricted to only using types which implement the IPerson interface:

```
var members = new List<Member>() { /* ... */ };
IEnumerable<Member> membersOfAge = SelectOfAgeGeneric(members);
```

You might wonder why it is better to have a generic method with the IPerson interface constraint instead of simply replacing the generic type parameter T with IPerson, as shown here:

```
public static IEnumerable<IPerson>
SelectOfAgeNonGeneric(IEnumerable<IPerson> persons)
{
```