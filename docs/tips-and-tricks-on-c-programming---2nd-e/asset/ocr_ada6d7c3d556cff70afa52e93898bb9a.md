# Explanation

The program basically asks for a solution which can produce 4 if the parameter is 7 and vice-versa, i.e., can produce 7 if the parameter is 4. In the solution we have a function which is defined in such a way that if we pass 4 then it returns 7 and if 7 is passed then it will return 4. The concept behind this is when we XOR 7 with 3 then the result is 4, similarly XOR 4 with 3 to get 7. So the function will return the value by doing an XOR operation with the number passed to it. This program is only applicable for the values of 7 & 4.

# P. 29. Write a program to check whether the given unsigned number is a multiple of 3 or not without using division or modulo operators.

# Solution

```
main()
{
unsigned int number;
int ret;
printf("Enter a Number");
scanf("%d",&number);
ret = check(number);
if(ret == 1)
printf("%d is a Multiple of 3",
number);
else
printf("%d is not a Multiple of
3",number);
}
int check(unsigned int number)
{
while(number > 3)
```