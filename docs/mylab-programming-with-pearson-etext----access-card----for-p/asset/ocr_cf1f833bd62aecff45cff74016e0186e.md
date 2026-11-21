# DISPLAY 16.2 Same Thing Using Exception Handling (part 2 of 2)

# Sample Dialogue 2

```
Enter number of donuts:
12
Enter number of glasses of milk:
0
12 donuts, and No Milk!
Go buy some milk.
End of program.
```

at the code between the words try and catch. That code is basically the same as the code in Display 16.1, but rather than the big if-else statement (shown in color in Display 16.1) this new program has the following if statement (plus some simple nonbranching statements):

```
if (milk <= 0)
    throw donuts;
```

This if statement says that if there is no milk, then do something exceptional. That something exceptional is given after the word catch. The idea is that the normal situation is handled by the code following the word try, and that the code following the word catch is used only in exceptional circumstances. We have thus separated the normal case from the exceptional case. In this toy example, this separation does not really buy us too much, but in other situations it will prove to be very helpful. Let's look at the details.

The basic way of handling exceptions in C++ consists of the try-throw-catch threesome. A try block has the syntax

```
try
{
    Some_Code
}
```

This try block contains the code for the basic algorithm that tells the computer what to do when everything goes smoothly. It is called a try block because you are not 100 percent sure that all will go smoothly, but you want to "give it a try."

Now if something does go wrong, you want to throw an exception, which is a way of indicating that something went wrong. The basic outline, when we add a throw, is as follows:

```
try
{
```