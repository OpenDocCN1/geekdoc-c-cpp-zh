You can assign an expression of the appropriate value type directly to a nullable variable. The following examples are all legal:

```
```csharp
int? i = null;
int j = 99;
i = 100; // Copy a value type constant to a nullable type
i = j; // Copy a value type variable to a nullable type
```
```

You should note that the converse is not true. You cannot assign a nullable variable to an ordinary value type variable. So, given the definitions of variables i and j from the preceding example, the following statement is not allowed:

```
```csharp
j = i; // Illegal
```
```

This makes sense when you consider that the variable i might contain null, and j is a value type that cannot contain null. This also means that you cannot use a nullable variable as a parameter to a method that expects an ordinary value type. If you recall, the Pass.Value method from the preceding exercise expects an ordinary int parameter, so the following method call will not compile:

```
```csharp
int? i = 99;
Pass.Value(i); // Compiler error
```
```

> Note Take care not to confuse nullable types with the null-conditional operator. Nullable types are indicated by appending a question mark to the type name, whereas the null-conditional operator is appended to the variable name.

# ## Understanding the properties of nullable types

A nullable type exposes a pair of properties that you can use to determine whether the type actually has a non-null value and what this value is. The HasValue property indicates whether a nullable type contains a value or is null. You can retrieve the value of a non-null nullable type by reading the Value property, like this:

```
```csharp
int? i = null;
if (...i.hasValue)
{
    // If i is null, then assign it the value 99
    i = 99;
}
else
{
    // If i is not null, then display its value
    Console.WriteLine(i.Value);
}
```
```