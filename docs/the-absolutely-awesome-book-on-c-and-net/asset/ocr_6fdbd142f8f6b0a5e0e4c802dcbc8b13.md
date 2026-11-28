# Q76. When to create Custom Attributes and how to inspect them at runtime?

Attributes can be used to declaratively annotate a language construct (assembly, type or its member) with some additional information which can then be used by a different piece of code.

Many attributes are already a part of the Base Class Library (BCL), e.g. the ones used by different types of serialization. In addition to those, you're also allowed to create your own attributes which you can inspect at runtime using reflection.

For example, you can create an attribute for marking type properties as not nullable:

```
[AttributeUsage(AttributeTargets.Property)]
public class NotNullableAttribute : Attribute {
public string ErrorMessage { get; set; } = "Null value is not allowed.";
public NotNullableAttribute()
{ }
```