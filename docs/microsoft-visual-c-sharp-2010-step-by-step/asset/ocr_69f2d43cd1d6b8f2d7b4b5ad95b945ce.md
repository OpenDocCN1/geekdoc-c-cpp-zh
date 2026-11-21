You can assign an expression of the appropriate value type directly to a nullable variable. The following examples are all legal:

```
int? i = null;
int j = 99;
i = 100; // Copy a value type constant to a nullable type
i = j; // Copy a value type variable to a nullable type
```

You should note that the converse is not true. You cannot assign a nullable value to an ordinary value type variable. So, given the definitions of variables i and j from the preceding example, the following statement is not allowed:

```
j = i; // Illegal
```

This makes sense if you consider that the variable i might contain null, and j is a value-type that cannot contain null. This also means that you cannot use a nullable variable as a parameter to a method that expects an ordinary value type. If you recall, the Pass.Value method from the preceding exercise expects an ordinary int parameter, so the following method call will not compile:

```
int? i = 99;
Pass.Value(i); // Compiler error
```

# Understanding the Properties of Nullable Types

Nullable types expose a pair of properties that you can use and that you have already met in Chapter 6, “Managing Errors and Exceptions.” The HasValue property indicates whether a nullable type contains a value or is null, and you can retrieve the value of a non-null nullable type by reading the Value property, like this:

```
int? i = null;
...
if (i.HasValue)
{
    i = 99;
}
else
{
    Console.WriteLine(i.Value);
}
```

Recall from Chapter 4, “Using Decision Statements,” that the NOT operator (!) negates a Boolean value. This code fragment tests the nullable variable i, and if it does not have a value (it is null), it assigns the value 99; otherwise, it displays the value of the variable. In this example, using the HasValue property does not provide any benefit over testing for a null value directly. Additionally, reading the Value property is a long-winded way of reading the contents of the variable. However, these apparent shortcomings are caused by the fact that int? is a very simple nullable type. You can create more complex value types and use them to declare nullable variables where the advantages of using the HasValue and Value properties become more apparent. You will see some examples in Chapter 9, “Creating Value Types with Enumerations and Structures.”