Using this structure, the array in Program 8-33 could now be initialized as follows:

```
PayInfo workers[NUM_EMPS] = { PayInfo(10, 9.75),
PayInfo(15, 8.65),
PayInfo(20, 10.50) };
```

Notice that the syntax for initializing members in an array of structures is the same as for initializing members in an array of objects. It is different from the syntax presented in Chapter 7 for initializing a single structure.

# Checkpoint

For questions 8.34-8.38, assume the Product structure is declared as follows:

```
struct Product
{
string description; // Product description
int partNum; // Part number
double cost; // Product cost
};
```

+   8.34 Add two constructors to the Product structure declaration. The first should be a default constructor that sets the description member to the null string and the partNum and cost members to zero. The second constructor should have three parameters: a string, an int, and a double. It should copy the values of the arguments into the description, partNum, and cost members.

+   8.35 Write a definition for an array named items that can hold 100 Product structures.

+   8.36 Write statements that store the following information in the first element of the items array you defined in question 8.35.

Description: Claw Hammer Part Number: 547 Part Cost: $8.29

+   8.37 Write a loop that displays the contents of the entire items array you created in question 8.35.

+   8.38 Write the definition for an array of five Product structures, initializing the first three elements with the following information:

| Description | Part Number | Cost |
| :--- | :--- | :--- |
| Screwdriver | 621 | $ 1.72 |
| Socket set | 892 | 18.97 |
| Claw hammer | 547 | 8.29 |

+   8.39 Write a structure declaration called Measurement that holds an int named miles and a double named hours.

+   8.40 Write a structure declaration called Destination, with the following members:
+   city, a string object
+   travelTime, a Measurement structure (declared in Checkpoint 8.39)

+   8.41 Define an array of 20 Destination structures (see Checkpoint 8.40). Write statements that store the following information in the fifth array element:
+   City: Tupelo Miles: 375 Hours: 7.5