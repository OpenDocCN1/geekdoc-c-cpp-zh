This will produce an XML representation of the serialized instance:

```
```xml
<Person xmlns="http://schemas.datacontract.org/2004/07/
Serialization.DataContract" xmlns:i="http://www.w3.org/2001/
XMLSchema-instance">
<FirstName>John</FirstName>
<LastName>Doe</LastName>
<dateOfBirth>1990-01-01T00:00:00</dateOfBirth>
</Person>
```
```

The same serializer instance can be used for deserialization. The returned object must be manually cast to the correct type:

```
```csharp
using (var stream = File.OpenRead(path))
{
    var deserialized = (Person)serializer.ReadObject(stream);
}
```
```

Data contract serialization will automatically serialize the complete object graph consisting of different types referenced through properties and fields. By default, it can't handle cycles in the graph as in the following example of nodes for a doubly linked list:

```
```csharp
[DataContract]
public class Node<T>
{
    [DataMember]
    public T Value { get; set; }

    [DataMember]
    public Node<T> Next { get; set; }

    [DataMember]
    public Node<T> Previous { get; set; }
}
```
```

```
```csharp
var firstNode = new Node<int> { Value = 1 };
var secondNode = new Node<int> { Value = 2 };
firstNode.Next = secondNode;
secondNode.Previous = firstNode;
```
```