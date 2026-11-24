The signed qualifier can be used to explicitly tell the compiler that a particular variable is a signed quantity. Its use is primarily in front of the char declaration, and further discussion is beyond the scope of this book.

# Type id

The id data type is used to store an object of any type. In a sense, it is a generic object type. For example, this line declares number to be a variable of type id:

```
id number;
```

Methods can be declared to return values of type id, like so:

```
- (id) newObject: (id) type;
```

This declares an instance method called newObject that takes a single integer argument called type and returns a value of type id. Note that id is the default type for return and argument type declarations. So, the following declares a class method that returns a value of type id:

```
+ allocWithZone:
```

The id data type is an important data type used often in this book. We mention it in passing here for the sake of completeness. The id type is the basis for very important features in Objective-C known as polymorphism and dynamic binding, which Chapter 9, “Polymorphism, Dynamic Typing, and Dynamic Binding,” discusses extensively.

Table 4.1 summarizes the basic data types and qualifiers.

| Type | Constant Examples | NSLog chars |
| :--- | :--- | :--- |
| char | 'a', '\n' | %c |
| short int | — | %hi, %hx, %ho |
| unsigned short int | — | %hu, %hx, %ho |
| int | 12, -97, 0xFFE0, 0177 | %i, %x, %o |
| unsigned int | 12U, 100U, 0xFFu | %u, %x, %o |
| long int | 12L, 2001, 0xFFfL | %li, %lx, %lo |
| unsigned long int | 12LU, 100Ux, 0xFFuL | %lu, %lx, %lo |
| long long int | 0xE5e5e5e5LL, 500ll | %lli, %llx, %llo |
| unsigned long long int | 12Ull, 0xFeeULL | %llu, %llx, %llo |
| float | 12.34, 3.1e-5, 0x1.5p10, 0x1.5P-1 | %f, %e, %g, %a |
| double | 12.34, 3.1e-5, 0x.1p3 | %f, %e, %g, %a |
| long double | 12.341, 3.1e-5l | %Lf, %Le, %Lg |
| id | nil | %p |