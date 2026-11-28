You can also indicate that one type parameter must be derived from another type parameter:

```
```
public class GenericClass<T, U> where T : U
{
    // ...
}
```
```

# # Generic Methods

In addition to generic classes, you can have individual methods that use generics as well. These can be a part of any class or struct; generic or regular. Like with generic classes, this is useful when you want to have a set of methods that are identical, except for the type that it works on. To do this, you simply list the generic type parameters after the method name but before the parentheses like this:

```
```
public T LoadObject<T>(string fileName) { ... }
```
```

Like with classes, you can use as many generic type parameters as you want, apply generic constraints, and also use the generic type parameters in the method's parameter list and return type:

```
```
public T Convert<T, U>(T item) where T : class
{
    // ...
}
```
```

To use a generic method, you would do the following:

```
```
Person person = LoadObject<Person>("person1.txt");
```
```

# # The Default Operator

C# includes an operator that will produce the default value for any specific type. This looks like this:

```
```
int value = default(int);
```
```

In short, the default value for a type is as close to 0 in meaning as possible. Specifically:

+   - For all of the integer and floating point types, that's a value of 0.
+   - For **bold**, it's false.
+   - For a `char`, it is the character whose numeric value is 0—that is the NULL control character.
+   - For an enum, it will be a 0. This applies even if you've assigned non-zero values to all of your enum members.
+   - For a class, including `string` and arrays, it will be `null`.
+   - For a struct, each element will take on the default value for its type.

The default operator is useful when you are using generics and need to assign a value to a variable of a generic type. If you don't know much about the generic type, then it's hard to do this. For example, if you don't know if something is a value or reference type, then you can't do something like this:

```
```
T returnValue = null;
```
```

You can't assign it null, because it might not be a reference type. Likewise, you can't assign it a value of 0 or anything else.

In these cases, all you can do is assign it the default value:

```
```
T returnValue = default(T);
```
```