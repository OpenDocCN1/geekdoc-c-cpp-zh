Yes, the definition of the union type union numbers is syntactically valid. The amount of the memory allocated to a union object is equal to the size of its largest member. Since the largest member in the given union type union numbers is three (i.e. of 4x10=40 bytes), the size of an object of the union type union numbers would be 40.

# 23. Is the following piece of code syntactically correct? If yes, what would its output be?

```
typedef struct error
{
    int warning, error, exception;
} error;
main()
{
    error err;
    error err=2;
    switch(err)
    {
        case 1: printf("Some warnings are there\n"); break;
        case 2: printf("Some error occurred\n"); break;
        case 3: printf("Some exception is there\n");
    }
}
```

Yes, the following piece of code is syntactically correct and on execution outputs ‘Some error occurred’. Based upon the context, the compiler can distinguish between the different usages of the name error. For example, in the statement error err; the usage of error is treated as the typedef name. In the statement error=2; the usage of error is treated as the member name. If there would have been a statement like struct error err; the usage of error would have been treated as the structure tag name.

# 24. How can I keep track of which field of a union is in use?

There is no automatic way to keep a track of which union field is in use. However, we can create a type with an additional member, which keeps a record of the union field currently in use. The following code segment illustrates the definition of such type:

```
struct trackunion
{
    enum (UNKNOWN, CHAR, INT, FLOAT, LONG, DOUBLE) code;
    union
    {
        char a;
        int b;
        float c;
        long d;
        double e;
    } u;
}
```

Initially, the value of code is set to UNKNOWN, because it is not known that which union field is in use. After that, whenever a value is assigned to a union field, the code field is set appropriately. Thus, the code field keeps a track of which union field is being last written to.

# 25. What are the differences between a symbolic constant and an enumeration constant?

The important differences between symbolic constants and enumeration constants are as follows: