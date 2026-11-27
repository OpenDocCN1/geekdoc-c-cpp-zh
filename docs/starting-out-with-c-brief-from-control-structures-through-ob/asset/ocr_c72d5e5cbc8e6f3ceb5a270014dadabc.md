```
void changeMe(int myValue)
{
   // Change the value of myValue to 0.
   myValue = 0;

   // Display the value in myValue.
   cout << "Now the value is " << myValue << endl;
}
```

> Program Output
> number is 12
> Now the value is 0
> Now back in main again, the value of number is 12

Even though the parameter variable myValue is changed in the changeMe function, the argument number is not modified. The myValue variable contains only a copy of the number variable.

The changeMe function does not have access to the original argument. When only a copy of an argument is passed to a function, it is said to be passed by value. This is because the function receives a copy of the argument's value, and does not have access to the original argument.

Figure 6-8 illustrates that a parameter variable's storage location in memory is separate from that of the original argument.

# Figure 6-8

![](bbox=[0.3, 0.55, 0.7, 0.73])

> NOTE: Later in this chapter you will learn ways to give a function access to its original arguments.