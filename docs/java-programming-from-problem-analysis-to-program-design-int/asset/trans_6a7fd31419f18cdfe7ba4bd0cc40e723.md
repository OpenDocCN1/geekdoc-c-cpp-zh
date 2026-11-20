

分配特定类型的内存空间。但是，对于 String 类型的引用变量，我们也可以使用赋值运算符来分配内存空间以存储字符串，并将字符串赋值给 String 变量。请考虑以下语句：

```
String str; //Line 1
```

语句：

```
str = "Hello"; //Line 2
```

如果不存在值为 "Hello" 的 String 对象，则创建一个，并将该对象的引用存储在 str 中（参见图 7-7）。

![](img/385f0ac1812333f7bf8ea10e955cbe13_452_0.png)

图 7-7 变量 str 和字符串对象

我们假设存储字符串 "Hello" 的内存空间地址为 1500。现在假设你执行以下语句之一：

```
str = "Hello There";
```

或以下语句：

```
str = str + " There";
```

这两条语句的效果如图 7-8 所示。

![](img/385f0ac1812333f7bf8ea10e955cbe13_452_1.png)

图 7-8 执行语句 str = "Hello There"; 或 str = str + " There"; 后的 str

请注意，字符串 "Hello There" 存储在不同的位置。现在很明显，每当你将不同的字符串赋值给 String 变量时，该 String 变量都会指向不同的对象。换句话说，当字符串被创建并赋值给 String 变量时，该字符串无法被更改。请注意，类 String 不包含任何允许更改现有字符串的方法。

如果你将 String 变量（即 String 类型的引用变量）作为参数传递给方法，并在方法中使用赋值运算符更改字符串，你可能会认为你更改了传递给实际参数的字符串。但情况并非如此。实际参数的字符串保持不变；新字符串被赋值给形式参数。以下示例进一步说明了这一概念。

## 示例 7-9 作为参数的 String 对象

请考虑以下程序：

```
// This program illustrates how String objects as parameters work.
public class StringObjectsAsParameters
{
   public static void main(String[] args)
   {
      String str = "Hello";
      System.out.println("Line 6: str before "
                         + "calling the method "
                         + "stringParameter: " + str); //Line 6
      stringParameter(str); //Line 7
      System.out.println("Line 8: str after "
                         + "calling the method "
                         + "stringParameter: " + str); //Line 8
   } //end main
   public static void stringParameter(String pStr)
   {
      System.out.println("Line 12: In the method "
                         + "stringParameter:"); //Line 12
      System.out.println("Line 13: pStr before "
                         + "changing its value: "
                         + pStr); //Line 13
      pStr = "Sunny Day"; //Line 14
      System.out.println("Line 15: pStr after "
                         + "changing its value: "
                         + pStr); //Line 15
   } //end stringParameter
} //Line 17
```

### 示例运行：

Line 6: str before calling the method stringParameter: Hello
Line 12: In the method stringParameter
Line 13: pStr before changing its value: Hello
Line 15: pStr after changing its value: Sunny Day
Line 8: str after calling the method stringParameter: Hello

前面的程序的工作原理如下：第 5 行的语句将 str 声明为 String 变量，并将字符串 "Hello" 赋值给它（参见图 7-9）。

![](img/385f0ac1812333f7bf8ea10e955cbe13_454_0.png)

图 7-9 第 5 行语句执行后的变量

第 6 行的语句输出第一行输出。第 7 行的语句调用方法 stringParameter。实际参数是 str，形式参数是 pStr，因此 str 的值被复制到 pStr。因为这两个参数都是引用变量，str 和 pStr 指向同一个字符串，即 "Hello"（参见图 7-10）。

![](img/385f0ac1812333f7bf8ea10e955cbe13_454_1.png)

图 7-10 第 7 行语句执行前的变量

控制权转移到方法 stringParameter。接下来执行的语句在第 12 行，它输出第二行输出。第 13 行的语句输出第三行输出。请注意，该语句还输出 pStr 引用的字符串，打印的值是字符串 "Hello"。接下来执行的语句在第 14 行。该语句使用赋值运算符，并将字符串 "Sunny Day" 赋值给 pStr。执行第 14 行的语句后，str 不再引用与 pStr 相同的字符串（参见图 7-11）。

![](img/385f0ac1812333f7bf8ea10e955cbe13_455_0.png)

图 7-11 第 14 行语句执行后的变量

第 15 行的语句输出第四行。请注意，打印的值是字符串 "Sunny Day"。执行此语句后，控制权返回到第 8 行的方法 main（参见图 7-12）。

![](img/385f0ac1812333f7bf8ea10e955cbe13_455_1.png)

图 7-12 第 15 行语句执行后的变量

因此，接下来执行的语句在第 8 行，它输出最后一行输出。请注意，str 仍然引用同一个字符串，即 "Hello"。

> 注意 前面的示例表明，将 String 变量作为参数传递时应当小心。

## 类 StringBuffer

如果你想将字符串作为参数传递给方法，并希望更改实际参数，可以使用类 StringBuffer。类 StringBuffer 与类 String 类似。但是，赋值给 StringBuffer 变量的字符串可以被更改。

类 StringBuffer 包含方法 append，它允许你将字符串追加到现有字符串；以及方法 delete，它允许你删除字符串的所有字符。它还包含其他用于操作字符串的方法。

赋值运算符不能与 StringBuffer 变量一起使用。你必须使用运算符 new 来（最初）为字符串分配内存空间。

以下示例说明了如何将 StringBuffer 类型的对象作为参数传递。

## 示例 7-10

```
// This program illustrates how StringBuffer objects as
// parameters work.
public class StringBufferObjectsAsParameters
{
   public static void main(String[] args)
   {
      StringBuffer str = new StringBuffer("Hello");

      System.out.println("Line 6: str before " +
                         "calling the method " +
                         "stringBufferParameter: " +
                         str);

      stringBufferParameter(str);

      System.out.println("Line 8: str after " +
                         "calling the method " +
                         "stringBufferParameter: " +
                         str);
   } //end main

   public static void stringBufferParameter
                        (StringBuffer pStr)
   {
      System.out.println("Line 12: In the method " +
                         "stringBufferParameter ");

      System.out.println("Line 13: pStr before " +
                         "changing its value: " +
                         pStr);

      pStr.append(" There");

      System.out.println("Line 15: pStr after " +
                         "changing its value: " +
                         pStr);
   } //end stringBufferParameter
}
```

### 示例运行：

Line 6: str before calling the method stringBufferParameter: Hello
Line 12: In the method stringBufferParameter
Line 13: pStr before changing its value: Hello
Line 15: pStr after changing its value: Hello There
Line 8: str after calling the method stringBufferParameter: Hello There

前面的程序的工作原理如下：第 5 行的语句将 str 声明为 StringBuffer 类型的引用变量，并将字符串 "Hello" 赋值给它（参见图 7-13）。

![](img/385f0ac1812333f7bf8ea10e955cbe13_457_0.png)

图 7-13 第 5 行语句执行后的变量

第 6 行的语句输出第一行输出。第 7 行的语句调用方法 stringBufferParameter。实际参数是 str，形式参数是 pStr。str 的值被复制到 pStr。因为这两个参数都是引用变量，str 和 pStr 指向同一个字符串，即 "Hello"（参见图 7-14）。

![](img/385f0ac1812333f7bf8ea10e955cbe13_457_1.png)

图 7-14 第 7 行语句执行前的变量

然后控制权转移到方法 stringBufferParameter。接下来执行的语句在第 12 行，它产生第二行输出。第 13 行的语句产生第三行输出。该语句还输出 pStr 指向的字符串，打印的值就是该字符串。第 14 行的语句使用方法 append 将字符串 "There" 追加到 pStr 指向的字符串。执行此语句后，pStr 指向字符串 "Hello There"。然而，这也更改了赋值给变量 str 的字符串。当第 14 行的语句执行时，str 指向与 pStr 相同的字符串（参见图 7-15）。

![](img/385f0ac1812333f7bf8ea10e955cbe13_457_2.png)

图 7-15 第 14 行语句执行后的变量

