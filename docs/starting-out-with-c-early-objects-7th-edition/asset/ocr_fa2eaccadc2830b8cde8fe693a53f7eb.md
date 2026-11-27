pointer to const double. The following function shows such an example:

```
void displayGrossPay(const double *rate, int size)
{
    // the compiler won't allow rate to be changed
    // or any element of rate to be changed
    for (int count = 0; count < size; count++)
    {
        cout << "Enter hours for employee "
             << (count + 1) << ": ";
        cin >> hours[count];
        grossPay[count] = hours[count] * rate[count];
    }
}
```

In the function header, notice that the rates parameter is defined as a pointer to const double. It should be noted that the word const is applied to the thing that rates points to, not rates itself. This is illustrated in Figure 10-6.

# Figure 10-6

![](bbox=[0.04, 0.48, 0.6, 0.65])

Because rates is a pointer to a const, the compiler will not allow us to write code that changes the thing that rates points to.

When passing the address of a constant into a pointer variable, the variable must be defined as a pointer to a constant. If the word const has been left out of the definition of the rates parameter, a compiler error would have resulted.

# Passing a Non-Constant Argument into a