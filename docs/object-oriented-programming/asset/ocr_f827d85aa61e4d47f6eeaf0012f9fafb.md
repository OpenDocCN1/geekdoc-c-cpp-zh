![](bbox=[0.32, 0.15, 0.74, 0.305])

Figure 25: Showing the Output of the ContinueDemo Program

In Figure 25, because of execution of the continue statement 12 is not displayed and the next iteration of the loop starts.

That was all about the continue statement. Let s now discuss about another kind of jump statement available in Java called return statement.

+   Using return Statement

The return statement causes the control of execution to return back to the caller of the method. Let's understand the use of return statement with the help of the ReturnDemo.java file as shown in Listing 26 (you can find the ReturnDemo.java file on the CD in the code/chapter 4 folder):

+   Listing 26: Using the return Statement

```
class Returndemo
{
public static void main(String args[])
{
int input=Integer.parseInt(args[0]);
int result=square(input);
System.out.println(result);
}
public static int square(int x)
{
return x*x;
}
}
```

In Listing 26, the square() method accepts an integer value, calculates its square value, and returns that value to the main() method, which is its calling method. In the main() method, you are calling the square() method and passing the input that is supplied by the user at run time. In our case, you are directly calling the square() method since it is a static method as the static methods can be called directly inside a static context. Figure 26 shows the output of Listing 26: