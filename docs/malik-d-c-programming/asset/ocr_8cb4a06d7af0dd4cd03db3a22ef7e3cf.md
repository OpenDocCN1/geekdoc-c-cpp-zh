```
//Overload the operator for nonconstant arrays
const Type& operator[](int index) const;
//Overload the operator for constant arrays
.
.
.
private:
Type *list; //pointer to the array
int arraySize;
};
```

in which Type is the data type of the array elements.

The definitions of the functions to overload the operator [] for classTest are:

```
//Overload the operator [] for nonconstant arrays
Type& classTest::operator[](int index)
{
    assert(0 <= index && index < arraySize);
    return list[index]; //return a pointer of the
    //array component
}
```

```
//Overload the operator [] for constant arrays
const Type& classTest::operator[](int index) const
{
    assert(0 <= index && index < arraySize);
    return list[index]; //return a pointer of the
    //array component
}
```

**NOTE** The preceding function definitions use the assert statement. (For an explanation of the assert statement, see Chapter 4 or the Appendix.)

Consider the following statements:

```
classTest list1;
classTest list2;
const classTest list3;
```

In the case of the statement:

```
list1[2] = list1[3];
```

the body of the operator function operator[] for nonconstant arrays is executed. In the case of the statement:

```
list1[2] = list3[5];
```

first, the body of the operator function operator[] for constant arrays is executed because list3 is a constant array. Next, the body of the operator function operator[] for nonconstant arrays is executed to complete the execution of the assignment statement for list1.