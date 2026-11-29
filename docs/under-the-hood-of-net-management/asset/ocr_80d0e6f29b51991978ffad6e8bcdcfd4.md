```
public int ForceAnError()
{
    return Int32.MaxValue + Int32.MaxValue;
}
public int Add(int x, int y)
{
    return x + y;
}
```

# Listing 4.16: Forcing an overflow exception.

The ForceAnError method will generate a compile-time error even though the Check for overflow/underflow option is not checked. This is a runtime setting and this error can be detected at compile time. This advanced build setting is intended only to avoid the overhead of an unnecessary check.

Now we call the add method, passing in Int32.MaxValue for both parameters. We don't get a compile-time error because the compiler is simply not that smart, but we also don't get the expected result. We get an overflow calculation and the wrong answer. What answer do we get? Amazingly, we get -2.

Overflowing Int32.MaxValue by 1 will make the variable Int32.MinValue, -2,147,483,648. That leaves 2,147,483,646 left in the second variable. Add them together to get -2. The reason why Int32.MaxValue + 1 results in Int32.MinValue is because of "Two's Complement" arithmetic. This is how negative numbers are represented in a binary system. In a Two's Complement representation, the Most Significant Bit (MSB) in the number is always 1. A positive number has the normal binary representation for the number with leading zeros to fill up to the MSB. To convert this to a negative number, the bits are inverted with a bitwise NOT operation. We then add 1 to the resulting value. In binary, Int32.MaxValue = 0111 1111 1111 1111 1111 1111 1111 1111. Following this formula, Int32.MinValue = 1000 0000 0000 0000 0000 0000 0000 0000. Looking at the two values in binary, you can hopefully see how adding 1 to Int32.MaxValue results in Int32.MinValue.