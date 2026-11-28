This issue is common enough that back in C# 2.0, they added a feature called anonymous methods to deal with it. Anonymous methods allow you to define a method “in line,” without a name.

I’m not going to go into a whole lot of detail about anonymous methods here, because lambda expressions mostly replaced them.

To accomplish what we were trying to do with an anonymous method, instead of creating a whole method named IsEven, we could do the following:

```
numbers.Where(delegate(int number) { return (number % 2 == 0); });
```

If you take a look at that, you can see that we’re basically taking the old IsEven method and sticking it in here, “in line.”

This solves our two problems. We no longer have a named method floating around filling up our namespace, and the code that does the work is now at the same place as the code that needs the work.

I know, I know. You’re probably saying, “But that code is not very readable! Everything’s just smashed together!” And you’re right. Anonymous methods solved some problems, while introducing others. You would have to decide which set of problems works best for you, depending on your specific case.

But this finally brings us to lambda expressions.

# # Lambda Expressions

Basically, a lambda expression is simply a method. More specifically, it is an anonymous method that is written in a different form that (theoretically) makes it a lot more readable. Lambda expressions were new in C# 3.0.

> **In Depth**
> **The Name “Lambda.”** The name “lambda” comes from lambda calculus, which is the mathematical basis for programming languages. It is basically the programming language people used before there were computers at all. (Which is kind of strange to think about.) “Lambda” would really be spelled with the Greek letter lambda (λ) but the keyboard doesn’t have it, so we just use “lambda.”

Creating a lambda expression is quite simple. Returning to the IsEven problem from earlier, if we want to create a lambda expression to determine if a variable was even or odd, we would write the following:

```
x => x % 2 == 0
```

The lambda operator (=>) is read as “goes to” or “arrow.” (So, to read this line out loud, you would say “x goes to x mod 2 equals 0” or “arrow x mod 2 equals 0.”) The lambda expression is basically saying to take the input value, x, and mod it with 2 and check the result against 0.

You may also notice with a lambda expression, we didn’t use return. The code on the right side of the => operator must be an expression, which evaluates to a single value. That value is returned, and its type becomes the return type of the lambda expression.

This version is the equivalent of all of the other versions of IsEven that we wrote earlier in this chapter. Speaking of that earlier code, this is how we might use this along with everything else:

IEnumerable<int> evens = numbers.Where(x => x % 2 == 0);

```
IEnumerable<int> evens = numbers.Where(x => x % 2 == 0);
```

It may take a little getting used to, but generally speaking it is much easier to read and understand than the other techniques that we used earlier.