# Explanation

In the above program the function float string takes two parameters, one is the float and another is a character array. It converts the float into a string and stores it in the character array.

The floating type value is divided into two parts

+   (i) Integral value
+   (ii) Fractional value

Each part is converted into string and stored in the character array one after another separated by "." . At first we are checking whether the value is negative or not. If the value is negative, then we convert it to positive and put a '-' character in the 1st position of the character array.

# P. 28. Write a function in different way that will return f(7) = 4 or f(4)=7.

# Solution

```
main()
{
    int n;
    n = show(7);
    printf("%d\n", n);
    n = show(4);
    printf("%d\n", n);
}
int show(int x)
{
    return x^3;
}
```