```
{
   int value = 4;
   cout << "In main, value is " << value << endl;
   cout << "Now calling doubleNum..." << endl;
   doubleNum(value);
   cout << "Now back in main. value is " << value << endl;
   return 0;
}
//***************************************************************
// Definition of doubleNum.
// The parameter refVar is a reference variable. The value *
// in refVar is doubled. *
//***************************************************************
void doubleNum(int &refVar)
{
   refVar *= 2;
}
```

**Program Output**
In main, value is 4
Now calling doubleNum...
Now back in main. value is 8

The parameter refVar in Program 6-25 “points” to the value variable in function main. When a program works with a reference variable, it is actually working with the variable it references, or points to. This is illustrated in Figure 6-15.

# Figure 6-15

![](bbox=[0.355, 0.635, 0.645, 0.735])

Recall that function arguments are normally passed by value, which means a copy of the argument’s value is passed into the parameter variable. When a reference parameter is used, it is said that the argument is passed by reference.

Program 6-26 is a modification of Program 6-25. The function getNum has been added. The function asks the user to enter a number, which is stored in userNum. userNum is a reference to main’s variable value.