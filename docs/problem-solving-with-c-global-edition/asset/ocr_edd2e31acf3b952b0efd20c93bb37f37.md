division. To compute the absolute value we use the predefined function labs. The function labs returns the absolute value of its argument, just like the function abs, but labs takes an argument of type long and returns a value of type long. The function labs is in the library with header file cstdlib, just like the function abs. (Some versions of C++ do not include labs. If your implementation of C++ does not include labs, you can easily define the function for yourself.)

# Implementation of digit_to_int (Optional)

The definition of the function digit_to_int from Display 11.3 is reproduced here:

```
int digit_to_int(char c)
{
    return (static_cast<int>(c) - static_cast<int>('0'));
}
```

At first glance, the formula for the value returned may seem a bit strange, but the details are not too complicated. The digit to be converted—for example, '3'—is the parameter c, and the returned value will turn out to be the corresponding int value—in this example, 3. As we pointed out in Chapters 2 and 6, values of type char are implemented as numbers. Unfortunately, the number implementing the digit '3', for example, is not the number 3. The type cast static_cast<int>(c) produces the number that implements the character c and converts this number to the type int. This changes c from the type char to a number of type int but, unfortunately, not to the number we want. For example, static_cast<int>('3') is not 3, but is some other number. We need to convert static_cast<int>(c) to the number corresponding to c (for example, '3' to 3). So let's see how we must adjust static_cast<int>(c) to get the number we want.

We know that the digits are in order. So static_cast<int>('0') + 1 is equal to static_cast<int>('1'), static_cast<int>('1') + 1 is equal to static_cast<int>('2'); static_cast<int>('2') + 1 is equal to static_cast<int>('3'), and so forth. Knowing that the digits are in order is all we need to know in order to see that digit_to_int returns the correct value. If c is '0', the value returned is

```
static_cast<int>(c) - static_cast<int>('0')
```

which is

```
static_cast<int>('0') - static_cast<int>('0')
```

So digit_to_int('0') returns 0.

Now let's consider what happens when c has the value '1'. The value returned is then static_cast<int>(c) - static_cast<int>('0'), which is static_cast<int>('1') - static_cast<int>('0'). That equals (static_