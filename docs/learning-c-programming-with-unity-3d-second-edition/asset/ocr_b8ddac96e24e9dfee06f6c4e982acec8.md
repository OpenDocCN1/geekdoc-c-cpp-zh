use the faster n & 1 == 1 to check for an odd number. We can tell if a number is negative using a bit; if (someNumber & (1<<31)) != 0, then we have a negative number. This checks for the last digit, which is at 1<<31 and looks to see if it’s a 1 or a 0. If it’s 1, then it’s negative; otherwise it’s positive.

Not all these tricks are necessarily faster than using more regular math functions. We can check the 1<<31 bit. But perhaps it’s just easier to check if someNumber > 0 to see if it’s positive or not. However, knowing how bits work is interesting.

If you need to know whether two values are both negative, both positive, or different, then you can check with the following:

```
```csharp
int a = 20;
int b = 1;
bool same = ((a ^ b) > 0);
Debug.Log(same);
```
```

If a and b are positive, the same is true; otherwise if a and b are different signs, then the same is false. This condition works only when the bit at 1 holds a sign for positive or negative. Simple tricks like this can be used in various situations.

The following function will help with the above examples by printing out each digit.

```
```csharp
string BitsToString(int number, int digits)
{
    char[] binary = new char[digits];
    int digit = digits - 1;
    int place = 0;
    while (place < digits)
    {
        int d = number & (1 << place);
        if (d != 0)
        {
            binary[digit] = '1';
        }
        else
        {
            binary[digit] = '0';
        }
        digit--;
        place++;
    }
    return new string(binary);
}
```
```

```
```csharp
Debug.Log(BitsToString(42, 8));
// 00101010
```
```

The above code uses int d, which is a check for a 1 or a 0 at the place in the given number. Each iteration of the while loop increments the place and decrements which digit we’re looking at. If d is 0, then we add a 0 to the char[] array; otherwise we add a 1. With the above code, we can check out the first 4 bits or all 32 bits of an int.

# 8.11.5 What We've Learned

These tutorials got into quite low-level concepts. Finding practical game play applications for these concepts may not be readily evident. However, the concepts do provide an important foundation for your understanding of C#.