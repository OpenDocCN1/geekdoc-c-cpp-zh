![](bbox=[0.25, 0.05, 0.85, 0.38])

# ### Value Semantics and Reference Semantics

There is another important consequence of the value vs. reference type discussion, which relates to equality. By default, two things are considered equal if the bits and bytes stored in the two variables are the same. For a value type like `int`, two things can be equal if they represent the same value:

```
```csharp
int a = 88;
int b = 88;
```
```csharp
bool areEqual = (a == b); // Will be true
```
```

While `a` and `b` are independent memory locations, the bits and bytes used to represent a value of `88` are identical. When two things are equal because their values are equal, they have *value semantics*. Value types have value semantics.

In contrast, consider these two `int` arrays:

```
```csharp
int[] a = new int[] { 1, 2, 3 };
int[] b = new int[] { 1, 2, 3 };

bool areEqual = (a == b); // Will be false!
```
```

Even though `a` and `b` both contain references to `int` arrays containing 1, 2, and 3, `a` and `b` are not equal. They hold references to two different arrays on the heap. Since the two variables contain different references, they will not be equal, even though the data at the other end of the reference are an exact match. They are only equal if they reference the same object on the heap. When two things are equal only if they are the same reference, they have *reference semantics*.

By default, reference types have reference semantics. But notably, C# allows a type to redefine what equality means for itself. Some reference types redefine equality to be more like value semantics. The `string` type does this. For example:

```
```csharp
string a = "Hello";
string b = "Hel" + "lo";
```
```