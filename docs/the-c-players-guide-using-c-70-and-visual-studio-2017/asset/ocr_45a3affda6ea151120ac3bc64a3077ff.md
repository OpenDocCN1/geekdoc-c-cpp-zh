Making things in general immutable has many benefits, but for structs, you should definitely have a preference for making them immutable. (Sometimes the overhead performance cost associated with creating lots of objects will supersede the usefulness of immutable types, for example.)

# The Built-In Types are Aliases

Back in Chapter 6, we took a look at all of the primitive or built-in types that C# has. This includes things like **int**, **float**, **bool**, and **string**. In Chapter 16, we looked at value types vs. reference types, and we discovered that these primitive types are value types, except for **string** which is a reference type.

In fact, more than just being value types, they are actually structs! This means that everything we’ve been learning about structs also applies to these built-in types.

Even more, all of the primitive types are *aliases* for other structs (or class, in the case of the **string** type). We’ve been working with things like the **int** type. But behind the scenes the C# compiler is simply changing this over to a struct that is defined in the same kind of way that we’ve seen here. In this case, it is the Int32 struct (**System.Int32**).

So while we’ve been writing code that looks like this:

```
int x = 0;
```

We could have also used this:

```
Int32 x = new Int32();
Int32 y = 0;          // Or combined.
int z = new Int32();   // Or combined another way. It’s all the same thing.
int w = new int();     // Yet another way...
```

The following table identifies the aliases for each of the built-in types:

| Primitive Type | Alias For: |
| :--- | :--- |
| bool | System.Boolean |
| byte | System.Byte |
| sbyte | System.SByte |
| char | System.Char |
| decimal | System.Decimal |
| double | System.Double |
| float | System.Single |
| int | System.Int32 |
| uint | System.UInt32 |
| long | System.Int64 |
| ulong | System.UInt64 |
| object | System.Object |
| short | System.Int16 |
| ushort | System.UInt16 |
| string | System.String |

With only a few of exceptions, the “real” struct name is the same as the keyword version, just with different capitalization. Keywords in C# are all lowercase by convention, but nearly everybody will capitalize type names, which explains that difference.