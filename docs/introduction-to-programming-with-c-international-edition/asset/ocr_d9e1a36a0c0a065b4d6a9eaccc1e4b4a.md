The following loop assigns 0 to myList[0], 1 to myList[1], ... and 9 to myList[9]:

```
for (int i = 0; i < 10; i++)
{
    myList[i] = i;
}
```

**Caution**
Accessing array elements using indexes beyond the boundaries (e.g., myList[-1] and myList[10]) causes an out-of-bounds error. Out of bounds is a serious error. Unfortunately, the C++ compiler does not report it. Be careful to ensure that array indexes are within bounds.

out-of-bounds error

# 7.2.3 Array Initializers

C++ has a shorthand notation, known as the array initializer, which declares and initializes an array in a single statement, using the following syntax:

array initializer

```
elementType arrayName[arraySize] = {value0, value1, ..., valuek};
```

For example,

```
double myList[4] = {1.9, 2.9, 3.4, 3.5};
```

This statement declares and initializes the array myList with four elements, making it equivalent to the statements shown below:

```
double myList[4];
myList[0] = 1.9;
myList[1] = 2.9;
myList[2] = 3.4;
myList[3] = 3.5;
```

**Caution**
Using an array initializer, you must declare and initialize the array in one statement. Splitting it would cause a syntax error. Thus, the next statement is wrong:

double myList[4];
myList = {1.9, 2.9, 3.4, 3.5};

**Note**
C++ allows you to omit the array size when declaring and creating an array using an initializer. For example, the following declaration is fine:

double myList[] = {1.9, 2.9, 3.4, 3.5};

The compiler automatically figures out how many elements are in the array.

implicit size

**Note**
C++ allows you to initialize a part of the array, for example, the following statement assigns values 1.9 2.9 to the first two elements of the array. The other two elements will be set to zero.

double myList[4] = {1.9, 2.9};

Note that if an array is declared, but not initialized, all its elements will contain “garbage.” like all other local variables.

partial initialization