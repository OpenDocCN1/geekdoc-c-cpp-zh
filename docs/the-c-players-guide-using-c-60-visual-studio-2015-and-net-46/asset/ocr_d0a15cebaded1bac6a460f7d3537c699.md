```
int maximum = int.MaxValue;
int minimum = int.MinValue;
```

# Overflow and Underflow

Think about this. A short can have a maximum value of up to 32767. So what if we do this?

```
short a = 30000;
short b = 30000;
short sum = (short)(a + b); // The sum will be too big to fit into a short.
// What happens?
```

First of all, I should point out that when you do math with the byte or short type, it will automatically convert them to the int type. So in the code above, I've had to do an explicit cast to get it back to a short.

Try out that code, and print out the sum variable at the end and see what you get.

Mathematically speaking, it should be 60000, but the computer gives a value of -5536.

When a mathematical operation causes something to go beyond the allowed range for that type, we get a thing called overflow. What happens is worth paying attention to. For integer types (byte, short, int, and long), the most significant bits (which overflowed) get dropped. This is especially strange, because the computer then interprets it as wrapping around. This is why we end up with a negative value in our example. You can easily see this happening if you start with the maximum value for a particular type (for example, short.MaxValue) and adding 1 to it. You'll end up at the minimum value.

For the floating point types, things happen differently. Because they have PositiveInfinity and NegativelInfinity defined, instead of wrapping around, they become infinity.

Another similar condition called underflow that can occur sometimes with floating point types.

Imagine you have a very large floating point number. Something like 1,000,000,000,000,000,000,000.0. A float can store that number. Now let's say you have another very small number, like 0.0000000000000001. You can store that as a float as well. However, if you add the two together, a float cannot store the result: 1,000,000,000,000,000,000,000.0000000000000001.

A float just simply cannot be that big and that precise at the same time. Instead, the addition would result in 1,000,000,000,000,000,000,000,000 again. This is perhaps close enough for most things. But still, potentially valuable information is lost. This happens because floating point types have a certain number of digits of accuracy. Starting at the first digit that matters, it can only keep track of so many other digits before it just can't keep track of it anymore.

Underflow is not nearly as common as overflow, and it's entirely possible you may never encounter a time where it matters.

# Incrementing and Decrementing

Let's talk about one final awesome feature of C#.

Perhaps you've noticed that lots and lots of times in this book, I've tried to add 1 to a value. We've already seen two ways of doing this:

```
int a = 3;
a = a + 1; // Normal addition operator, and then assign it to the variable.
```