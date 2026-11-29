```
for_each (coll.begin(), coll.end(), // range
          AddValue(10));            // operation

PRINT_ELEMENTS(coll,"after adding 10:  ");

// add value of first element to each element
for_each (coll.begin(), coll.end(), // range
          AddValue(*coll.begin())); // operation

PRINT_ELEMENTS(coll,"after adding first element: ");
}
```

After the initialization, the collection contains the values 1 to 9:

initialized: 1 2 3 4 5 6 7 8 9

The first call of for_each() adds 10 to each value:

```
for_each (coll.begin(), coll.end(), // range
          AddValue(10));            // operation
```

Here, the expression AddValue(10) creates an object of type AddValue that is initialized with the value 10. The constructor of AddValue stores this value as the member theValue. Inside for_each(), "()" is called for each element of coll. Again, this is a call of operator() for the passed temporary function object of type AddValue. The actual element is passed as an argument. The function object adds its value 10 to each element. The elements then have the following values:

after adding 10: 11 12 13 14 15 16 17 18 19

The second call of for_each() uses the same functionality to add the value of the first element to each element. This call initializes a temporary function object of type AddValue with the first element of the collection:

```
AddValue(*coll.begin())
```

The output is then as follows:

after adding first element: 22 23 24 25 26 27 28 29 30

See Section 11.4, page 520, for a modified version of this example, in which the AddValue function object type is a template for the type of value to add.

With this technique, two different function objects can solve the problem of having a function with two states at the same time. For example, you could simply declare two function objects and use them independently:

```
AddValue addx(x); //function object that adds value x
AddValue addy(y); //function object that adds value y
```

```
for_each (coll.begin(),coll.end(), // add value x to each element
          addx);
...
```