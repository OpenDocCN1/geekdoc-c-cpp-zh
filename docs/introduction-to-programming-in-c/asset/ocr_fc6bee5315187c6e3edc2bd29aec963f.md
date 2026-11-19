**Explanation:** The ~ operator produces the ones complement of a value. The complement process is carried from right to left through the bits of a field, including any sign bit. Any bits that are on are turned off, and any bits that are off are turned on.

# **Example:**

In an int field defined and initialized to 1, the ones/units bit is the only bit that is turned on. Applying the ~ operator the contents of the field turns off the ones bit and turns on all of the others, including the sign bit, as shown below.

```
int x = 1;
cout << "bitwise ones complement of " << x << " is " << ~x << endl;
bitwise ones complement of 1 is -2
```

**Note:** there is also a **bitwise twos complement**, for which there is no C++ operator. The twos complement is useful to provide an exact binary correspondence between the absolute value of a negative number and its corresponding positive number. To obtain the twos complement of a negative number, we add 1 to the one's complement. Thus, the bitwise twos complement of 1 is equal to -2 + 1, or -1.

# **E.2 Operator << bitwise left-shift**

**General format:** a << b, where a is a defined variable and b is a term which is either a defined int variable or an integer constant

**Explanation:** The << operator left-shifts the contents of the variable a by the number of bits specified by the term b.

# **Example:**