27. Look at the following array definition.

```
double sales[8][10];
```

+   A) How many rows does the array have?
+   B) How many columns does the array have?
+   C) How many elements does the array have?
+   D) Write a statement that stores 3.52 in the last column of the last row in the array.

Questions 28–30 are for students who have covered Chapter 7 on classes and structures. These questions use the following Car structure declaration.

```
struct Car
{
 string make,
 model;
 int year;
 double cost;
}
// Constructors
Car()
{ make = model = ""; year = cost = 0; }
Car(string mk, string md, int yr, double c)
{ make = mk; model = md; year = yr; cost = c; }
};
```

28. Define an array named collection that holds 25 Car structures.

29. Define an array named forSale that holds 35 Car structures. Initialize the first three elements with the following data:

| Make | Model | Year | Cost |
|---|---|---|---|
| Ford | Taurus | 2006 | $21,000 |
| Honda | Accord | 2004 | $11,000 |
| Jeep | Wrangler | 2007 | $24,000 |

30. Write a loop that will step through the array you defined in question 29, displaying the contents of each element.

# Algorithm Workbench

31. The arrays array1 and array2 each hold 25 integer elements. Write code that copies the values in array1 to array2.

32. The following code totals the values in each of two arrays described in question 31. Will the code print the correct total for both arrays? Why or why not?

```
int total = 0; // Accumulator
int count; // Loop counter
// Calculate and display the total of the first array.
for (count = 0; count < 25; count++)
total += array1[count];
cout << "The total for array1 is " << total << endl;
// Calculate and display the total of the second array.
for (count = 0; count < 25; count++)
total += array2[count];
cout << "The total for array2 is " << total << endl;
```