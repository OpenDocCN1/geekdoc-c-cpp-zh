

```java
import java.io.*;
import java.util.*;

public class StudentGrade
{
   public static void main(String[] args)
   {
      //Declare and initialize the variables      //Step 1
      double test1, test2, test3, test4, test5;
      double average;
      String firstName;
      String lastName;

      try
      {
         Scanner inFile = new Scanner
            (new FileReader("test.txt"));         //Step 2

         PrintWriter outFile =
            new PrintWriter("testavg.out");       //Step 3

         firstName = inFile.next();                //Step 4
         lastName = inFile.next();                 //Step 4

         outFile.println("Student Name: "
            + firstName + " "
            + lastName);                          //Step 5

         //Step 6 - retrieve the five test scores
         test1 = inFile.nextDouble();
         test2 = inFile.nextDouble();
         test3 = inFile.nextDouble();
         test4 = inFile.nextDouble();
         test5 = inFile.nextDouble();

         outFile.printf("Test scores: %5.2f %5.2f %5.2f "
            + "%5.2f %5.2f %n", test1,
            test2, test3, test4,
            test5);                               //Step 7

         average = (test1 + test2 + test3 + test4
            + test5) / 5.0;                       //Step 8

         outFile.printf("Average test score: %5.2f %n",
            average);                             //Step 9

         outFile.close();                          //Step 10
      }
      catch (FileNotFoundException fnfeRef)
      {
         System.out.println(fnfeRef.toString());
      }
      catch (Exception eRef)
      {
         System.out.println(eRef.toString());
      }
   }
}
```

**示例运行：** 如果输入文件不存在，将打印以下消息：

```
java.io.FileNotFoundException: test.txt (The system cannot find the file specified)
```

`try` 块包含打开输入文件和输出文件的语句。它还包含输入和输出语句。第一个 `catch` 块捕获 `FileNotFoundException`，第二个 `catch` 块捕获所有类型的异常。如示例运行所示，如果输入文件不存在，`try` 块中步骤 2 的语句会抛出 `FileNotFoundException`，该异常由第一个 `catch` 块捕获并处理。

## 重新抛出和抛出异常

当在 `try` 块中发生异常时，控制权会立即传递给第一个匹配的 `catch` 块。通常，`catch` 块会执行以下操作之一：

- 完全处理异常。
- 部分处理异常。在这种情况下，`catch` 块要么重新抛出同一异常，要么抛出另一个异常供调用环境处理。
- 重新抛出同一异常供调用环境处理。

示例 11-3 到 11-6 中的 `catch` 块处理了异常。重新抛出或抛出异常的机制在以下情况下非常有用：当 `catch` 块捕获异常，但 `catch` 块无法处理该异常，或者 `catch` 块决定应由调用环境处理该异常时。这允许程序员在一个位置提供异常处理代码。

重新抛出异常或抛出异常通过 `throw` 语句完成。`throw` 语句可以抛出受检异常或未受检异常。

异常是特定类类型的对象。因此，如果你拥有异常对象的引用，可以使用该引用来抛出异常。在这种情况下，由 `catch` 块捕获的异常重新抛出的一般语法是：

```
throw exceptionReference;
```

示例 11-7 展示了如何重新抛出由 catch 块捕获的异常。

## 示例 11-7

考虑以下 Java 代码：

```java
//RethrowExceptionExmpl
import java.util.*;
public class RethrowExceptionExmpl
{
    static Scanner console = new Scanner(System.in);
    public static void main(String[] args)        //Line 1
    {
        int number;                               //Line 2
        try                                       //Line 3
        {
            number = getNumber();                 //Line 4
            System.out.println("Line 5: number = "
                             + number);           //Line 5
        } catch (InputMismatchException imeRef)   //Line 6
        {
            System.out.println("Line 7: Exception "
                             + imeRef.toString()); //Line 7
        }
    }
    public static int getNumber()
            throws InputMismatchException         //Line 8
    {
        int num;                                  //Line 9
        try                                       //Line 10
        {
            System.out.print("Line 11: Enter an "
                             + "integer: ");      //Line 11
            num = console.nextInt();              //Line 12
            System.out.println();                 //Line 13
            return num;                           //Line 14
        } catch (InputMismatchException imeRef)   //Line 15
        {
            throw imeRef;                         //Line 16
        }
    }
}
```

### 示例运行：

示例运行 1：（在此示例运行中，用户输入被遮阴。）

```
Line 11: Enter an integer: 56
```

```
Line 5: number = 56
```

示例运行 2：（在此示例运行中，用户输入被遮阴。）

```
Line 11: Enter an integer: 56t7
```

```
Line 7: Exception java.util.InputMismatchException
```

前面的程序包含方法 getNumber，该方法读取一个整数并将其返回给方法 main。如果用户输入的数字包含非数字字符，方法 getNumber 会抛出 InputMismatchException。第 15 行的 catch 块捕获此异常。与其处理此异常，不如方法 getNumber 重新抛出此异常（参见第 16 行的语句）。

方法 main 中第 6 行的 catch 块也捕获 InputMismatchException。

在示例运行 1 中，方法 getNumber 成功读取数字并将其返回给方法 main。在示例运行 2 中，用户输入了一个无效数字。第 12 行的语句抛出 InputMismatchException，该异常由从第 15 行开始的 catch 块捕获并重新抛出。第 16 行的语句执行后，控制权返回到方法 main（第 4 行），该方法抛出由方法 getNumber 抛出的 InputMismatchException。第 6 行的 catch 块捕获此异常，第 7 行的语句输出相应消息。

示例 11-7 说明了如何重新抛出由 catch 块捕获的同一异常。当发生异常时，系统会创建特定异常类的对象。事实上，你也可以创建自己的异常对象，并使用 throw 语句抛出它们。在这种情况下，throw 语句使用的一般语法是：

```
throw new ExceptionClassName(messageString);
```

当然，你可以先创建对象，然后在 throw 语句中使用对象的引用。

示例 11-8 说明了如何创建和抛出异常对象。

## 示例 11-8

```java
//RethrowExceptionExmp2
import java.util.*;
public class RethrowExceptionExmp2
{
    static Scanner console = new Scanner(System.in);
    public static void main(String[] args) //Line 1
    { //Line 2
        int number; //Line 2
        try //Line 3
        {
            number = getNumber(); //Line 4
            System.out.println("Line 5: number = " //Line 5
            + number); //Line 5
        } //Line 6
        catch (InputMismatchException imeRef) //Line 6
        {
            System.out.println("Line 7: Exception " //Line 7
            + imeRef.toString()); //Line 7
        }
    }
    public static int getNumber() //Line 8
    throws InputMismatchException
    {
        int num; //Line 9
        try //Line 10
        {
            System.out.print("Line 11: Enter an integer: " //Line 11
            + "Integer: "; //Line 11
            num = console.nextInt(); //Line 12
            System.out.println(); //Line 13
            return num; //Line 14
        } catch (InputMismatchException imeRef) //Line 15
        {
            System.out.println("Line 16: Exception " //Line 16
            + imeRef.toString()); //Line 16
            throw new InputMismatchException //Line 17
            ("getNumber"); //Line 17
        }
    }
}
```

### 示例运行：（在此示例运行中，用户输入被遮阴。）

Line 11: 输入一个整数: 563r
Line 16: 异常 java.util.InputMismatchException
Line 17: 异常 java.util.InputMismatchException: getNumber

前面的程序与示例 11-7 中的程序工作方式类似。区别在于方法 getNumber 中从第 15 行开始的 catch 块。第 15 行的 catch 块捕获一个 InputMismatchException，在第 16 行输出一条适当消息，然后在第 17 行创建一个带有消息字符串 "getNumber" 的 InputMismatchException 对象并抛出该对象。从第 6 行开始的

