```
var serializer = new XmlSerializer(typeof(Person));
serializer.Serialize(stream, person);
```

The generated XML will use the type and member names as element names:

```
<?xml version="1.0"?>
<Person xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:xsd="http://www.w3.org/2001/XMLSchema">
<FirstName>John</FirstName>
<LastName>Doe</LastName>
<DateOfBirth>1990-01-01T00:00:00</DateOfBirth>
</Person>
```

The same serializer instance can also be used for deserialization:

```
var deserialized = (Person)serializer.Deserialize(stream);
```

Attributes can be used for more control over the generated XML:

```
[XmlRoot("person")]
public class PersonWithAttributes
{
    [XmlElement("name")]
    public string FirstName { get; set; }

    [XmlIgnore]
    public string LastName { get; set; }

    [XmlAttribute("dateOfBirth")]
    public DateTime DateOfBirth { get; set; }
}
```

In the example we just saw, I used attributes to change the name of elements, to serialize members as XML attributes instead of elements, and to exclude a member from serialization. More attributes are available.

However, circular references in the object graph are not supported because the serializer has no concept of references. It fully serializes an instance on each encounter even if it is referenced multiple times in the object graph.

XML serialization also offers support for XML schemas. Using the xsd.exe command