

Exceptions do not allow the try block to finish, nor do they cause the catch block to execute.

You often can avoid using a finally block, but you would need repetitious code. For example, instead of using the finally block in the pseudocode in Figure 11-16, you could insert the statement “If the file is open, close it” as both the last statement in the try block and the second-to-last statement in the catch block, just before the program exits. However, writing code just once in a finally block is clearer and less prone to error.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_532_0.png)

Many well-designed programs that try code do not include catch blocks; instead, they contain only try-finally pairs. The finally block is used to release resources that other applications might be waiting for, such as database connections.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_532_1.png)

Java and C++ provide try and catch blocks. Java also provides a finally block, but C++ does not.

## 使用 finally 块

- 1. 当 finally 块位于 try 块之后时，无论 try 块是否识别到任何异常，它都会执行。
- 2. 通常，您使用 finally 块来执行在异常被抛出并捕获后必须发生的清理任务。
- 3. 位于 try...catch 对之后的语句可能永远不会执行，因为可能会发生未计划的异常，或者 try 或 catch 块可能包含退出应用程序的语句。

The false statement is #2. Typically, you use a finally block to perform clean-up tasks that must occur, regardless of whether any errors occurred or were caught.

## 处理来自外部方法的异常

An advantage of using object-oriented exception-handling techniques is the ability to deal with Exceptions appropriately as you decide how to handle them. When methods from other classes throw Exceptions, the methods do not have to catch them; instead, your calling program can catch them, and you can decide what to do.

For example, suppose you prompt a user to enter a value at the console and then call the Convert.ToInt32() method to convert the input to an integer with a statement such as the following:

```
int answer = Convert.ToInt32(Console.ReadLine());
```

If the user enters a noninteger value, a FormatException is generated from the Convert.ToInt32() method, but it is not caught and handled there. Instead, your program can catch the exception and you can take appropriate action for your specific application. For example, you might want to force the user to reenter a value, but a different program might force the value to a default value or display an error message and terminate the program. This flexibility is an advantage when you need to create specific reactions to thrown Exceptions. In many cases, you want a method to check for errors, but you do not want to require the method to handle an error if it finds one. Just as a police officer can deal with a speeding driver differently depending on circumstances, you can react to Exceptions specifically for your current purposes.

When you design classes containing methods that have statements that might throw Exceptions, you most frequently should create the methods so they throw the Exception, but do not handle it. Handling an Exception should be left to the client—the program that uses your class—so the Exception can be handled in an appropriate way for the application.

For example, consider the very brief PriceList class in Figure 11-17. The class contains a list of prices and a single method that displays one price based on a parameter subscript value. Because the DisplayPrice() method uses an array, an IndexOutOfRangeException might be thrown. However, the DisplayPrice() method does not handle the potential Exception.

```
class PriceList
{
   private static double[] price = {15.99, 27.88, 34.56, 45.89};
   public static void DisplayPrice(int item)
   {
      Console.WriteLine("The price is " +
      price[item].ToString("C"));
   }
}
```

### 图 11-17 PriceList 类

Figure 11-18 shows an application that uses the DisplayPrice() method. It calls the method in a try block and handles an IndexOutOfRangeException by displaying a price of $0. Figure 11-19 shows the output when a user enters an invalid item number.

```
using System;
public class PriceListApplication1
{
   public static void Main()
   {
      int item;
      try
      {
         Console.Write("Enter an item number >> ");
         item = Convert.ToInt32(Console.ReadLine());
         PriceList.DisplayPrice(item);
      }
      catch(IndexOutOfRangeException e)
      {
         Console.WriteLine(e.Message + " The price is $");
      }
   }
}
```

### 图 11-18 PriceListApplication1 程序

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_534_0.png)

### 图 11-19 用户输入无效项目编号时 PriceListApplication1 程序的输出

Figure 11-20 shows a different application that uses the same PriceList class, but handles the exception differently. In this case, the programmer wanted the user to keep responding until a correct entry was made. If an IndexOutOfRangeException is thrown from the try block, the try block is abandoned, isGoodItem is not set to true, and the catch block executes. Because isGoodItem remains false, the while loop continues to execute. Only when the first three statements in the try block are successful does the last statement execute, changing isGoodItem to true and ending the loop repetitions. Because the DisplayPrice() method in the PriceList class was written to throw an Exception but not handle it, the programmer of PriceListApplication2 could handle the Exception in a totally different manner from the way it was handled in PriceListApplication1. Figure 11-21 shows a typical execution of this program.

```
using System;
public class PriceListApplication2
{
    public static void Main()
    {
        int item = 0;
        bool isGoodItem = false;
        while(!isGoodItem)
        {
            try
            {
                Console.Write("Enter an item number >> ");
                item = Convert.ToInt32(Console.ReadLine());
                PriceList.DisplayPrice(item);
                isGoodItem = true;
            }
            catch(IndexOutOfRangeException e)
            {
                Console.WriteLine("You must enter a number less " +
                    "than 4");
                Console.WriteLine("Please reenter item number ");
            }
        }
        Console.WriteLine("Thank you");
    }
}
```

### 图 11-20 PriceListApplication2 程序

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_535_0.png)

### 图 11-21 用户多次输入无效项目编号时 PriceListApplication2 程序的输出

## 处理来自外部方法的异常

- 1. 当其他类的方法抛出异常时，这些方法不必捕获它们；相反，您的调用程序可以捕获它们，并且您可以决定采取什么措施。
- 2. 通常，您不希望方法处理其自身的异常；在许多情况下，您希望方法检查错误，但不希望要求方法在发现错误时处理它。
- 3. 当您设计包含可能抛出异常的语句的方法的类时，您应该确保您的类适当地处理每个异常。

The false statement is #3. When you design classes containing methods that might throw Exceptions, you most frequently should create the methods so they throw the Exception, but not handle it.

## 通过调用堆栈跟踪异常

When one method calls another, the computer's operating system must keep track of where the method call came from, and program control must return to the calling method when the called method is complete. For example, if MethodA() calls MethodB(), the operating system has to “remember” to return to MethodA() when MethodB() ends. Similarly, if MethodB() calls MethodC(), then while MethodC() is executing, the computer needs to “remember” that it will return to MethodB() and eventually to MethodA(). The memory location where the computer stores the list of locations to which the system must return is known as the **调用堆栈**.

If a method throws an Exception and does not catch it, then the Exception is thrown to the next method “up” the call stack; in other words, it is thrown to the method that called the offending method. Consider this sequence of events:

- 1. MethodA() calls MethodB().
- 2. MethodB() calls MethodC().
- 3. MethodC() throws an Exception.

