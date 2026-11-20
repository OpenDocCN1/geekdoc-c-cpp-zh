This code displays the text / by zero on the console if b has a value of 0. You can get even more interesting output by using this line in the catch clause:

```
e.printStackTrace(System.out);
```

# Using a finally Block

A finally block is a block that appears after all the catch blocks for a statement. It's executed whether or not any exceptions are thrown by the try block or caught by any catch blocks. Its purpose is to let you clean up any mess that might be left behind by the exception, such as open files or database connections.

The basic framework for a try statement with a finally block is this:

```
try
{
   statements that can throw exceptions
}
catch (exception-type identifier)
{
   statements executed when exception is thrown
}
finally
{
   statements that are executed whether or not
   exceptions occur
}
```

Listing 8-3 shows a contrived but helpful example that demonstrates how to use the finally clause. In this example, a method called divideThese Numbers tries to divide the numbers twice. If the division fails the first time (due to a divide-by-zero exception), it tries the division again. Completely irrational, I know. But persistent, like a teenager.

# Listing 8-3: A Program That Uses a finally Clause

```
public class CrazyWithZeros
{
   public static void main(String[] args)
   {
      try
      {
         int answer = divideTheseNumbers(5, 0);   -->7
      }
      catch (Exception e)                          -->9
      {
         System.out.println("Tried twice, *
                              + "still didn't work!");
      }
   }
}
```