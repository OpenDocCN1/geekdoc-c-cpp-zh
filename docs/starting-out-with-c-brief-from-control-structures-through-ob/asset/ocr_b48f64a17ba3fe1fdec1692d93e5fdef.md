are known as _enumerators_. They represent the values that belong to the Day data type. Here is the general format of an enumerated type declaration:

```
enum TypeName { One or more enumerators };
```

Note that the enumerators are not enclosed in quotation marks, therefore they are not strings. Enumerators must be legal C++ identifiers.

Once you have created an enumerated data type in your program, you can define variables of that type. For example, the following statement defines workDay as a variable of the Day type:

```
Day workDay;
```

Because workDay is a variable of the Day data type, we may assign any of the enumerators MONDAY, TUESDAY, WEDNESDAY, THURSDAY, or FRIDAY to it. For example, the following statement assigns the value WEDNESDAY to the workDay variable.

```
Day workDay = WEDNESDAY;
```

So just what are these enumerators MONDAY, TUESDAY, WEDNESDAY, THURSDAY, and FRIDAY? You can think of them as integer named constants. Internally, the compiler assigns integer values to the enumerators, beginning with 0. The enumerator MONDAY is stored in memory as the number 0, TUESDAY is stored in memory as the number 1, WEDNESDAY is stored in memory as the number 2, and so forth. To prove this, look at the following code.

```
cout << MONDAY << endl << TUESDAY << endl
<< WEDNESDAY << endl << THURSDAY << endl
<< FRIDAY << endl;
```

This statement will produce the following output:

```
0
1
2
3
4
```

> **NOTE:** When making up names for enumerators, it is not required that they be written in all uppercase letters. For example, we could have written the enumerators of the Days type as monday, tuesday, etc. Because they represent constant values, however, many programmers prefer to write them in all uppercase letters. This is strictly a preference of style.

# Assigning an Integer to an enum Variable

Even though the enumerators of an enumerated data type are stored in memory as integers, you cannot directly assign an integer value to an enum variable. For example, assuming that workDay is a variable of the Day data type previously described, the following assignment statement is illegal.

```
workDay = 3; // Error!
```