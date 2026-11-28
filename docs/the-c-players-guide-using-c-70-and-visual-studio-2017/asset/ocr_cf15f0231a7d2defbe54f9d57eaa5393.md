If your method's return type is void, you don't need the return keyword anywhere, but it can still be used alone to return early:

```
static void DoSomething()
{
 int aNumber = 1;
 if(aNumber == 2)
 {
 return;
 }
 Console.WriteLine("This only gets printed if the 'return' statement wasn't executed.");
}
```

As soon as a return statement is hit, the flow of execution immediately goes back to where the method was called from—nothing more gets executed in the method.

You can't make the return type of a method be var. You must always explicitly state the type.

# Passing Stuff to a Method

Sometimes, we want a method to do stuff with certain pieces of information. We can hand stuff off to a method by putting what we want it to work with inside of the parentheses. Earlier, we made a method that was called CountToTen, which simply printed out the numbers 1 through 10. We can create an alternate method that requires you to supply a number to count to. The method could then be used to count to 10, 25, 1000, or anything else.

To do this, we need a way to hand off information for the method to use. This is done by putting a list of variables inside of the parentheses when we're defining the method. Our modified version of the CountToTen method, which works for any number, might look like this:

```
static void Count(int numberToCountTo)
{
 for(int current = 1; current <= numberToCountTo; current++)
 {
 Console.WriteLine(current);
 }
}
```

Where you define the method, you identify the variable's type and give it a name to use throughout the method. This particular kind of variable is called a parameter. The variable numberToCountTo is a parameter.

When you call a method that has a parameter, you "pass in" or hand off a value to the method by putting it in the parentheses:

```
Count(5);
Count(15);
```

This code, in conjunction with the example before it, will first print out the numbers 1 through 5, and then it will print out the numbers 1 through 15.

Like with the return value, a parameter must have an explicit type. You cannot use var.

# Passing in Multiple Parameters

You can also create a method that passes in multiple parameters. All of the parameters listed—everything inside of the parentheses—is called the parameter list. The code below is a simple example of passing two numbers into a Multiply method that multiplies them together, and returns the result:

```
static int Multiply(int a, int b)
{
```