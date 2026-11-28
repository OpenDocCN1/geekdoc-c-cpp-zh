5. Consider the following variable declarations. Write code that uses these variables to perform a matrix multiplication. The program should prompt the user for the sizes of the two matrices to be multiplied (from these, it can calculate the size of the result matrix). It should then dynamically allocate memory for the matrices and prompt the user for values for all entries in the matrix. Finally, the program should perform the matrix multiplication and report the result.

```
double   ***m1,**m2,**mr;
int      m1_rows,m1_cols,m2_rows,m2_cols,mr_rows,mr_cols;
```

Example: if the first matrix is 1 x 3 with values [1 7 4] and the second matrix is 3 x 2 with values [1 9] and [6 2] in each row, then the result matrix should be 1 x 2 with values [32 94].

6. A phonebook typically lists the name, address, and telephone number of everyone living in an area. Write code defining a structure template that could be used to store this data. Assume that a name and address will be no more than 30 characters each, and that a telephone number has exactly seven digits.

7. What is the exact output of the following code?

```
struct comp {
    char address[80];
    char phone[11];
} tc;

struct inv {
    char barcode[12];
    float price;
    struct comp *manuf;
};

main()
{
    struct inv s;
    sprintf(tc.address,"313 Main St. ");
    strcpy(tc.phone,"3035552479");
    s.price=6.42;
    strcpy(s.barcode,"1961354128");
    s.manuf=&tc;
    printf("%% %s\n",s.manuf->address[5],&(tc.phone[6]));
}
```

8. Use the following code to describe a rectangle. Assume the rectangle sides are parallel to the x and y axes (no rotation), and that the corners of the rectangle are located properly according to their compass designations in the structure.