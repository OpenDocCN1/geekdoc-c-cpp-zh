```
```cpp
union shareLD
 // Sharing memory between long and double
{
 double dval;
 long lval;
 };
```
```

This defines a union type `shareLD` that provides for the variables of type `long` and `double` to occupy the same memory. The union type name is usually referred to as a tag name. This statement is rather like a class definition, in that you haven't actually defined a union instance yet, so you don't have any variables at this point. Once the union type has been defined, you can define instances of a union in a declaration. For example:

```
```cpp
shareLD myUnion;
```
```

This defines an instance of the union type, `shareLD`, that you defined previously. You could also have defined `myUnion` by including it in the union definition statement:

```
```cpp
union shareLD
 // Sharing memory between long and double
{
 double dval;
 long lval;
} myUnion;
```
```

To refer to a member of the union, you use the direct member selection operator (the period) with the union instance name, just as you have done when accessing members of a class. So, you could set the `long` variable `lval` to 100 in the union instance `myUnion` with this statement:

```
```cpp
myUnion.lval = 100; // Using a member of a union
```
```

Using a similar statement later in a program to initialize the double variable `dval` will overwrite `lval`. The basic problem of using a union to store different types of values in the same memory is that, because of the way a union works, you also need some means of determining which of the member values is current. This is usually achieved by maintaining another variable that acts as an indicator of the type of value stored.

A union is not limited to sharing memory between two variables. If you wish, you can share the same memory between several variables. The memory occupied by the union will be that which is required by its largest member. For example, suppose you define this union:

```
```cpp
union shareDLF
{
 double dval;
 long lval;
 float fval;
} uinst = {1.5};
```
```

An instance of `shareDLF` will occupy 8 bytes, as illustrated in Figure 8-2.

![](bbox=[0.63, 0.68, 0.93, 0.92])