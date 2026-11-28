```
private string nameField;
private System.DateTime dateOfBirthField;
// <remarks/>
public string name {
    get
    return this.nameField;
    }
    set {
    this.nameField = value;
    }
}
```

```
// <remarks/>
[System.Xml.Serialization.XmlAttributeAttribute()]
public System.DateTime dateOfBirth {
    get
    return this.dateOfBirthField;
    }
    set {
    this.dateOfBirthField = value;
    }
}
```

The final serialization type in the .NET framework is binary serialization. As the name already implies, this one doesn’t produce an XML output. Serialized objects are represented as a binary stream of bytes with no textual representation.

For a type to be serializable with binary serialization, it must be annotated with the Serializable attribute:

```
[Serializable]
public class Person
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public int Age
    {
        get
```