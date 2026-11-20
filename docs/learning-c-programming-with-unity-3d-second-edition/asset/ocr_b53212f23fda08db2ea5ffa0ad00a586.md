With dynamically typed languages like Lua or UnrealScript, you can run into strange hard-to-track-down bugs. However, when it comes to a type we might see something like this:

```
var i = 1; // int?
if(i) // bool?
{
    Console.WriteLine("is " + i + " is true or a 12"); // int string or a bool?
    i = i * 0.1; // now is i a double?
}
```

In the above it's not clear what the variable i is supposed to be, is it a bool or an int or a double? When var above starts off as an integer, but we use it as a bool and then multiply it by a floating point value, what is it? What have we turned it into if we want to use it as something else, or how do we turn it back?

As we will see in Section 7.14.4, we are allowed to make some exceptions to the type of a variable. The keywords var and dynamic do mean you're expecting an unexpected type to be coming, but once it's there, you had better know what to do with it.

# ## 3.13.2 What We've Learned

We have glossed over the specifics of how numbers work in the computer's memory, but we'll get into that in Section 6.20.2. Superficially, we should know that not all numbers are the same. A byte is 8 bits, a nibble is 4. An int is 32 bits, and an int64 is 64 bits, but that's not all. A float is also 32 bits and a double is 64 bits, but these can't hold the same values as an int or int64.

The float and double use some of their bits called a mantissa to hold the numbers after the decimal. Therefore, 1.01 requires some of the bits to represent the 1, and these are called the significant digits. The mantissa uses some bits to represent the other 1 in the number. Then there are more bits set aside to tell C# where the dot (.) goes in the number, and these bits are called the exponent. Therefore, with 1.02, the exponent tells the mantissa 2 to move an extra zero after the dot, so 1.02 is the final result.

We take for granted the work going on under the hood to store a simple number. All of this happens thanks to many computer scientists who have worked in the last several decades. Konrad Zuse and John von Neumann introduced a system of floating point representation to computing in the 1940s, with the Z1 and later the Z3. Their system is roughly the same system in use today.

# ## 3.14 Type Casting, Numbers

Continue with the Types script from the previous chapter. Data in C# comes in various forms. Not just number type, but a class or any object for that matter becomes a new type of data. At least, numbers can be thought of as having comparable value. Casting is a tricky topic which we'll come back to a few more times.

The following is a simple exercise, but an important one nonetheless. When you start to deal with keeping score, or recording injuries to a monster, it's important that behaviors are predictable. Many problems begin to show up if the math you're using involves mixing numbers with decimal values like floats or doubles, or with integers which have no fractional value.

```
int hundredInt = 100;
```

Decimals are not allowed on an int value. In this case, 100.2 is not an int data type.

```
float hundredFloat = 100.0f;
double hundredDouble = 100.0;
```

Decimals are allowed for both float and double. The only caveat is that a float requires an f post fixed to the number when it's assigned.