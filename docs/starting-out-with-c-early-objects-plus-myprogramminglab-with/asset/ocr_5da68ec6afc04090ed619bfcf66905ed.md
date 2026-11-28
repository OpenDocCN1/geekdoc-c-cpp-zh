Figure 8-5 shows the contents of the hours array after the statement assigns 20 to hours[0].

# Figure 8-5

![](bbox=[0.195, 0.162, 0.805, 0.235])

> NOTE: Because values have not been assigned to the other elements of the array, question marks are used to indicate that the contents of those elements are unknown. If an array holding numeric values is defined globally, all of its elements are initialized to zero by default. Local arrays, however, have no default initialization value.

The following statement stores the integer 30 in hours[3]. Note that this is the fourth array element.

```
hours[3] = 30;
```

Figure 8-6 shows the contents of the array after this statement executes.

# Figure 8-6

![](bbox=[0.195, 0.495, 0.805, 0.565])

> NOTE: It is important to understand the difference between the array size declarator and a subscript. The number inside the brackets in an array definition is the size declarator. It specifies how many elements the array holds. The number inside the brackets in an assignment statement or any statement that works with the contents of an array is a subscript. It specifies which element is being accessed.

Array elements may receive values with assignment statements just like other variables. However, entire arrays may not receive values for all their elements at once. Assume the following two arrays have been defined.

```
int doctorA[5]; // Holds the number of patients seen by Dr. A
               // on each of 5 days.
int doctorB[5]; // Holds the number of patients seen by Dr. B
               // on each of 5 days.
```

The following are all legal assignment statements.

```
doctorA[0] = 31; // doctorA[0] now holds 31.
doctorA[1] = 40; // doctorA[1] now holds 40.
doctorA[2] = doctorA[0]; // doctorA[2] now also holds 31.
doctorB[0] = doctorA[1]; // doctorB[0] now holds 40.
```