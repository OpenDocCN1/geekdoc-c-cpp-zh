The GetFields() function is provided by System.Reflection. The character type reveals a list of the available fields in the class. A simple search through each field allows us to check and set values if the tag exists.

As a human reading a function like int AddInts(int a, int b), you're able to understand that it's a function with two arguments and an int return type. Reflection gives us the ability to read the function's arguments, return type, and its name. However, this might not be enough information to work with.

Reflection allows your code to make decisions based on attributes assigned to struct or class members. Once your code can read these attributes, you're able to apply logic and make decisions on which function to use. If we were able to assign additional information to a function or field, we would be able to better scheme up new ways to make our code smarter.

Attributes need to be prepared before they are used. A custom attribute is a class that inherits from the System.Attributes class. The class itself is also labeled as a special class that is used to define custom attributes.

# 8.10.4 Multiple Attributes

Each custom attribute should be specific. The special instructions or hint which you mark a field or function with should be for a specific use. If you need to add multiple attributes to a class member, then you can stack them.

```
[AttributeUsage(AttributeTargets.All, AllowMultiple = true, Inherited = true)]
```

The addition of AllowMultiple = true tells the attribute that you can stack different attributes over a class member. In addition, we can add the Inherited = true option to this attribute as well. This class tells anything inspecting this attribute that any child class inheriting the member will also have the accompanying attribute.

```
[AttributeUsage(AttributeTargets.All, AllowMultiple = true, Inherited = true)]
class SpecialAttribute : Attribute
{
}
```

```
[AttributeUsage(AttributeTargets.All, AllowMultiple = true, Inherited = false)]
class SuperficialAttribute : Attribute
{
}
```

```
[Special, Superficial]
class BaseThing
{
    SuperficialAttribute.SuperficialAttribute()
}
```

```
class SuperThing : BaseThing
{
}
```

In use, the above BaseThing class has both Special and SuperficialAttributes tagged. The superficial attribute has Inherited = false. This means that SuperThing, which inherits from BaseThing, will not have the superficial attribute.