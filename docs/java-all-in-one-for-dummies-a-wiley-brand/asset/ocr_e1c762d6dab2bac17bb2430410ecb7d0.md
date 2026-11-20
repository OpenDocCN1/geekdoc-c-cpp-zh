This for loop has the following pieces:

+   The initialization expression is int i = 1. This expression declares a variable named i of type int and assigns it an initial value of 1.

+   The test expression is i <= 10. As a result, the loop continues to execute as long as i is less than or equal to 10.

+   The count expression is i++. As a result, each time the loop executes, the variable i is incremented.

+   The body of the loop is the single statement System.out.println(i). As a result, each time the loop executes, the value of the i variable is printed to the console.

I made up the terms I use to describe the three expressions in a for loop. Officially, Java calls them the ForInit expression, the expression, and the ForUpdate expression. Don't you think my terms are more descriptive?

![](bbox=[0.11, 0.43, 0.2, 0.5])

# Scoping out the counter variable

If you declare the counter variable in the initialization statement, the scope of the counter variable is limited to the for statement itself. Thus, you can use the variable in the other expressions that appear within the parentheses and in the body of the loop, but you can't use it outside the loop. This example code causes a compiler error:

```
public class CountToTenError
{
   public static void main(String[] args)
   {
       for (int i = 1; i <10; i++)
       System.out.println(i);
       System.out.println("The final value of i is " +
       1);
   }
}
```

That's because the last statement in the main method refers to the variable i, which has gone out of scope because it was declared within the for loop.

You don't have to declare the counter variable in the for statement itself, however. The following program works: