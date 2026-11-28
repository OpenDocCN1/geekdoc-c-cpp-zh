```
else
{
    Console.WriteLine("You still have shields left. The world is safe.");
}
```

It doesn't have to end there, either. You could nest if statements inside of if statements inside of if statements inside of even more if statements. However, the fact that it is doable doesn't necessarily make it a good idea. Lots of nesting means the code is less readable. Use it when there's a need for it (and there will be) but you don't need to overdo it.

**Try It Out!**

Positive or Negative? One thing that a lot of people have trouble with is doing multiplication when negative numbers are involved. They typically run into trouble when trying to figure out if the result should be positive or negative.

You're going to write a program to help them! But there's a catch. In this example, you're banned from actually doing the multiplication to figure out the answer. (It would be all too easy to take two numbers and multiply them, and then check if the result is greater than or less than zero.) Instead, you will follow the same logic that a human has to follow to get your answer.

When you're multiplying two numbers together, if the two numbers have the same sign (both positive or both negative) the result is positive. If they have different signs, the result is negative.

Write the program that asks the user for two numbers and then, using the rule above, prints out whether the result should be positive or negative.

# The Conditional Operator ?:

Now that we know a little about logic, I want to bring up another operator in C#. Remember when we first talked about operators in Chapter 7, how we discussed unary and binary operators? Unary operators only work on one thing, (for example, the negative sign) while binary operators work on two things (addition or subtraction). I'm going to introduce a new operator, which is a ternary operator. This means it operates on three parts. This might seem kind of strange to you. It probably ought to. It's not a very normal thing to see in math or programming (though this specific operator is in many languages).

This operator is called the conditional operator, and it works quite a bit like an if-else statement. It uses the ? and : characters like this :

```
(boolean condition) ? value if true : value if false
```

In a practical example, it might look like this:

```
Console.WriteLine((score > 70) ? "You passed!" : "You failed.");
```

Everything that you do with the conditional operator could have been done without it. But it is a nice shorthand way to do things that can make things very readable. On the other hand, it can also reduce readability, so it isn't always a better choice. Just an alternative that you may find helpful.