```
Circle, move 5
Cross, move 6
Circle, move 7
Cross, move 8
```

# STRUCTURAL COMPARISON

Arrays as well as tuples implement the interfaces IStructuralEquatable and IStructuralComparable. These interfaces compare not only references but also the content. This interface is implemented explicitly, so it is necessary to cast the arrays and tuples to this interface on use. IStructuralEquatable is used to compare whether two tuples or arrays have the same content; IStructuralComparable is used to sort tuples or arrays.

NOTE Tuples are discussed in Chapter 13.

With the sample demonstrating IStructuralEquatable, the Person class implementing the interface IEquatable is used. IEquatable defines a strongly typed Equals method where the values of the FirstName and LastName properties are compared (code file StructuralComparison/Person.cs):

```
public class Person : IEquatable<Person>
{
    public int Id { get; }
    public string FirstName { get; }
    public string LastName { get; }

    public Person(int id, string firstName, string lastName)
    {
        Id = id;
        FirstName = firstName;
        LastName = lastName;
    }

    public override string ToString() => $"{Id}, {FirstName} {LastName}";

    public override bool Equals(object obj)
    {
        if (obj == null)
        {
            return base.Equals(obj);
        }
        return Equals(obj as Person);
    }

    public override int GetHashCode() => Id.GetHashCode();

    public bool Equals(Person other)
    {
        if (other == null)
        {
            return base.Equals(other);
        }
        return Id == other.Id && FirstName == other.FirstName &&
               LastName == other.LastName;
    }
}
```

Now two arrays containing Person items are created. Both arrays contain the same Person object with the variable name janet, and two different Person objects that have the same content. The comparison operator!= returns true because there are indeed two different arrays referenced from two variable names,