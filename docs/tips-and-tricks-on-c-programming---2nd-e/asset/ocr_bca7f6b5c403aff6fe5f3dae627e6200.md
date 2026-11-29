location and every time we come across a new line character in the file. When the pointer reaches the end of file then the sum contains the location from where the nth line from the last started.

# P. 39. Write a program to implement circular left shift by specified number of rotations.

# Solution

```
main()
{
    int rotatebits,number,y,i=1,noofbits;
    printf("Enter the value to be rotated:");
    scanf("%d",&number);
    printf("Enter the no of bits to be
    rotated: ");
    scanf("%d",&rotatebits);
    noofbits = sizeof(number)*8-1;
    while(i<=rotatebits)
    {
        y = number>>noofbits;
        y = y & 1;
        number = number<<1;
        number = number|y;
        i++;
    }
    printf("The Rotated Value is:%d\n",
    number);
}
```

# Explanation

The basic logic of the solution and also of circular left shift is that the MSB is shifted to LSB. In the given program code,