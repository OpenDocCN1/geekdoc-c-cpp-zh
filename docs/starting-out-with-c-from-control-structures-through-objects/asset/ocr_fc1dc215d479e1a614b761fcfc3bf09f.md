# 9.5 Initializing Pointers

**CONCEPT:** Pointers may be initialized with the address of an existing object.

Remember that a pointer is designed to point to an object of a specific data type. When a pointer is initialized with an address, it must be the address of an object the pointer can point to. For instance, the following definition of pint is legal because myValue is an integer:

```
int myValue;
int *pint = &myValue;
```

The following is also legal because ages is an array of integers:

```
int ages[20];
int *pint = ages;
```

But the following definition of pint is illegal because myFloat is not an int:

```
float myFloat;
int *pint = &myFloat; // Illegal!
```

Pointers may be defined in the same statement as other variables of the same type. The following statement defines an integer variable, myValue, and then defines a pointer, pint, which is initialized with the address of myValue:

```
int myValue, *pint = &myValue;
```

And the following statement defines an array, readings, and a pointer, marker, which is initialized with the address of the first element in the array:

```
double readings[50], *marker = readings;
```

Of course, a pointer can only be initialized with the address of an object that has already been defined. The following is illegal because pint is being initialized with the address of an object that does not exist yet:

```
int *pint = &myValue; // Illegal!
int myValue;
```

# Checkpoint

myprogramminglab www.myprogramminglab.com

+   9.1 Write a statement that displays the address of the variable count.

+   9.2 Write the definition statement for a variable f1tPtr. The variable should be a pointer to a float.

+   9.3 List three uses of the * symbol in C++.

+   9.4 What is the output of the following code?

```
int x = 50, y = 60, z = 70;
int *ptr;

cout << x << " " << y << " " << z << endl;
ptr = &x;
```