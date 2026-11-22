```
void lar_scalar(int a, int b, int c, int& lp, int& slp)
{
    int l, s, sl;
    l = a;
    if (b > l)
        l = b;
    if (c > l)
        l = c;
    s = a;
    if (b < s)
        s = b;
    if (c < s)
        s = c;
    sl = (a + b + c) - (l + s);
    lp = l;
    slp = s;
}
```

Input-Output:
Enter three numbers
4 5 6
Given Numbers: a = 4 b = 5 c = 6
Largest = 6
Second largest = 5

# Explanation

In Program 7.21, the function lar_scalar( ) is defined with five formal arguments. The arguments a, b and c are the plain variables of int type, whereas lp and slp are references to int type. The purpose of the function is to find out the largest and the second largest of the three numbers collected by the arguments a, b and c and assign them to the reference variables lp and slp respectively. The important point being highlighted here is that the function is provided with both values as well as references when it is called. On execution of the statement lar_scalar(a, b, c, l, sl); in the main( ), the variables l and sl belonging to the main( ) would collect the largest and the second largest of the numbers in the variables a, b and c respectively. Table 7.1 highlights the differences between call by value and call by reference.

| Call by value | Call by reference |
| :--- | :--- |
| Values are passed as arguments. | References are passed as arguments. |
| The functions operate on the copy of the actual arguments. As a result, no change is seen in the values of the actual arguments in the calling program. | The functions operate on the actual arguments themselves. As a result, values of the actual arguments are altered. |
| The functions can not return more than one value. | The effect of changing the values of more than one actual argument in the calling program is equivalent to returning more than one value. |
| Constants can be passed as arguments. | Constants can not be passed as arguments. |
| Example: For the function with the following prototype:
int max(int, int);
m = max(5, 6);
is a valid function call | Example: For the function with the following prototype:
int max(int&, int&);
m = max(5, 6);
is an invalid function call. |