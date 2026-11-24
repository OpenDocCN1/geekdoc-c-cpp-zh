```
} dictionary[1000] = {
    { .word = "a",                      .def = "first letter of the
      alphabet },
    { .word = "aardvark", .def = "a burrowing African
      mammal" },
    { .word = "aback",      .def = "to startle" }
};
```

An automatic structure variable can be initialized to another structure of the same type like this:

Click here to view code image

```
struct date tomorrow = today;
```

This declares the `date` structure variable `tomorrow` and assigns to it the contents of the (previously declared) `date` structure variable `today`.

A memberDeclaration that has the format

```
type fieldName : n
```

defines a field that is n bits wide inside the structure, where n is an integer value. Fields can be packed from left to right on some machines and from right to left on others. If fieldName is omitted, the specified number of bits are reserved, but cannot be referenced. If fieldName is omitted and n is 0, the field that follows is aligned on the next storage unit boundary, where a unit is implementation-defined. The type of field can be _Bool, int, signed int, or unsigned int. It is implementation-defined whether an int field is treated as signed or unsigned. The address operator (&) cannot be applied to a field, and arrays of fields cannot be defined.

# 4.3.3 Unions

The general format for declaring a union is as follows:

```
union name
{
    memberDeclaration
    memberDeclaration
    ...
} variableList;
```

This defines a union called name with members as specified by each memberDeclaration. Each member of the union shares overlapping storage space, and the compiler takes care of ensuring that enough space is reserved to contain the largest member of the union.

Variables can be declared at the time that the union is defined, or they can be subsequently declared using the notation