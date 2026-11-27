Program 8.30 could now be initialized as follows:

```
struct partnumber part100 = { "Piston return spring", 4482, 6.75 };
```

Notice that the syntax for initializing members in an array of structures is the same as for initializing members in an array of objects. It is different from the syntax presented in Chapter 7 for initializing a single structure.

# Checkpoint

For questions 8.34–8.38, assume the Product structure is declared as follows:

```
struct Product
{
    string description; // Product description
    int partNum; // Part number
    double cost; // Product cost
};
```

8.34 Add two constructors to the Product structure declaration. The first should be a default constructor that sets the description member to the null string and the partNum and cost members to 0. The second constructor should have three parameters: a string, an int, and a double. It should copy the values of the arguments into the description, partNum, and cost members.

8.35 Write a definition for an array named items that can hold 100 Product structures.

8.36 Write statements that store the following information in the first element of the items array you defined in question 8.35:

Description: Claw Hammer
Part Number: 547