Types with different implementations for the two Equals methods can manifest surprising behavior which can quickly result in subtle bugs. An example of such a class is the StringBuilder class:

```
var builder1 = new StringBuilder("string");
var builder2 = new StringBuilder("string");
Assert.IsTrue(builder1.Equals(builder2));

var asObject1 = (object)builder1;
Assert.IsFalse(asObject1.Equals(builder2));
```

StringBuilder implements the strongly-typed IEquatable<StringBuilder>.Equals method with value equality semantics. However, it doesn't override the Object.Equals method and keeps its reference equality semantics. As a result, the former returns true for two different StringBuilder instances with the same string contents, while the latter returns false.