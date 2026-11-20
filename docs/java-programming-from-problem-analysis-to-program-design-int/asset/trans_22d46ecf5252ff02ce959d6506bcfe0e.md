

## 完整程序清单

```java
//**************************************************
// Author: D. S. Malik
//
// Program Make Change: Given any amount of change expressed
// in cents, this program computes the number of half-dollars,
// quarters, dimes, nickels, and pennies to be returned,
// returning as many half-dollars as possible, then quarters,
// dimes, nickels, and pennies, in that order:
//**************************************************

import java.util.*;

public class MakeChange
{
   static Scanner console = new Scanner(System.in);

   static final int HALFDOLLAR = 50;
   static final int QUARTER = 25;
   static final int DIME = 10;
   static final int NICKEL = 5;

   public static void main(String[] args)
   {
      //declare variables
      int change;

      //Statements: Step 1 - Step 12
      System.out.print("Enter the change in cents: "); //Step 1
      change = console.nextInt(); //Step 2
      System.out.println();

      System.out.print("The change you entered is "
         + change); //Step 3

      System.out.print("The number of half dollars "
         + "to be returned is "
         + change / HALFDOLLAR); //Step 4

      change = change % HALFDOLLAR; //Step 5

      System.out.print("The number of quarters to be "
         + "returned is "
         + change / QUARTER); //Step 6

      change = change % QUARTER; //Step 7

      System.out.print("The number of dimes to be "
         + "returned is "
         + change / DIME); //Step 8

      change = change % DIME;                    //Step 9
      System.out.println("The number of nickels to be "
                   + "returned is " + change / NICKEL);   //Step 10
      change = change % NICKEL;                  //Step 11
      System.out.println("The number of pennies to be "
                   + "returned is " + change);           //Step 12
   }
}
```

示例运行：（在此示例运行中，用户输入部分已加阴影。）
以美分为单位输入找零金额：583
您输入的找零金额为 583
要返回的半美元硬币数量为 11
要返回的25美分硬币数量为 1
要返回的10美分硬币数量为 0
要返回的5美分硬币数量为 1
要返回的1美分硬币数量为 3

## 快速复习

- 1. Java 程序是类的集合。
- 2. 每个 Java 应用程序都有一个名为 main 的方法。
- 3. 单行注释以符号对 // 开头，可出现在行中的任何位置。多行注释位于 /* 和 */ 之间。
- 4. 编译器会忽略注释。
- 5. 在 Java 中，标识符是事物的名称。
- 6. Java 标识符由字母、数字、下划线字符 (_) 和美元符号 ($) 组成，且必须以字母、下划线或美元符号开头。
- 7. 保留字不能在程序中用作标识符。
- 8. Java 中的所有保留字都由小写字母组成（参见附录 A）。
- 9. Java 区分大小写。
- 10. 数据类型是一组值及其操作的集合。
- 11. 原始数据类型的三类为整型、浮点型和布尔型。
- 12. 整型数据类型用于处理整数。
- 13. 整型数据类型有五类——char、byte、short、int 和 long。
- 14. int 数据类型用于表示 -2147483648（= -2^31）到 2147483647（= 2^31 - 1）之间的整数。int 数据类型分配的内存为 4 字节。
- 15. short 数据类型用于表示 -32768（= -2^15）到 32767（2^15 - 1）之间的整数。short 数据类型分配的内存为 2 字节。
- 16. Java 使用 Unicode 字符集，该字符集包含 65536 个字符。ASCII 字符集包含 128 个值，是 Unicode 的子集。Unicode 的前 128 个字符（0-127）与 ASCII 相同。
- 17. 字符的排序序列是其在 Unicode 字符数据集中的预设编号。
- 18. 数据类型 float 和 double 用于处理浮点数。
- 19. float 数据类型可在 Java 中用于表示 -3.4E+38 到 3.4E+38 之间的任何实数。float 数据类型分配的内存为 4 字节。
- 20. double 数据类型可在 Java 中用于表示 -1.7E+308 到 1.7E+308 之间的任何实数。double 数据类型分配的内存为 8 字节。
- 21. float 值中有效数字的最大位数——即小数位数——为 6 或 7。double 类型值中有效数字的最大位数为 15。有效数字的最大位数称为精度。
- 22. float 类型的值称为单精度，double 类型的值称为双精度。
- 23. Java 中的算术运算符包括加法（+）、减法（-）、乘法（*）、除法（/）和取模（%）。
- 24. 取模运算符 % 给出除法的余数。
- 25. 整型表达式（或整数表达式）中的所有操作数都是整数，浮点表达式中的所有操作数都是小数。
- 26. 混合表达式是由整数和小数组成的表达式。
- 27. 在求值表达式中的运算符时，只有当运算符具有混合操作数时，整数才被视为小数部分为零的浮点数。
- 28. 可以使用强制类型转换运算符显式地将一种数据类型的值当作另一种类型处理。
- 29. 类 String 用于操作字符串。
- 30. 字符串是零个或多个字符的序列。
- 31. Java 中的字符串用双引号括起来。
- 32. 不包含任何字符的字符串称为空字符串。
- 33. 运算符 + 可用于连接两个字符串。
- 34. 在程序执行期间，命名常量的内容不能更改。
- 35. 命名常量通过使用保留字 final 来声明。
- 36. 命名常量在声明时初始化。
- 37. 所有变量必须在使用前声明。
- 38. Java 可能不会自动初始化所有声明的变量。
- 39. 每个变量都有一个名称、一个值、一个数据类型和一个大小。
- 40. 当向变量赋予新值时，旧值会被覆盖。
- 41. 只有赋值语句或输入（读取）语句可以更改变量的值。
- 42. 从标准输入设备输入是通过使用初始化为标准输入设备的 Scanner 对象来完成的。
- 43. 如果 console 是初始化为标准输入设备的 Scanner 对象，则表达式 console.nextInt() 从标准输入设备检索下一个整数。同样，表达式 console.nextDouble() 检索下一个浮点数，表达式 console.next() 从标准输入设备检索下一个字符串。
- 44. 当数据输入程序时，数据项（如数字）通常由空格、行或制表符分隔。
- 45. 自增运算符 ++ 将其操作数的值增加 1。
- 46. 自减运算符 -- 将其操作数的值减少 1。
- 47. 程序向标准输出设备输出是通过使用标准输出对象 System.out 和方法 print 与 println 来完成的。
- 48. 字符 `\` 称为转义字符。
- 49. 序列 `\n` 称为换行转义序列。
- 50. 包是相关类的集合。类由方法组成，方法旨在完成特定任务。
- 51. import 语句用于将包的组件导入程序。例如，语句：
`import java.util.*;`
将包 java.util 的（组件）导入程序。
- 52. 在 Java 中，import 是保留字。
- 53. 因为原始数据类型直接是 Java 语言的一部分，所以使用它们不需要任何 import 语句。
- 54. 类 String 包含在包 java.lang 中。无需导入来自包 java.lang 的类。系统会自动为您完成此操作。
- 55. 在 Java 中，分号用于终止语句。Java 中的分号称为语句终止符。
- 56. 包含 Java 程序的文件始终以扩展名 .java 结尾。
- 57. 提示行是告诉用户该做什么的可执行语句。
- 58. 对应于五个算术运算符 +、-、*、/ 和 %，Java 分别提供五个复合运算符 +=、-=、*=、/= 和 %=。

## 练习

- 1. 将以下语句标记为正确或错误。
  - a. 标识符可以是任何数字和字母序列。
  - b. 在 Java 中，保留字和预定义标识符之间没有区别。
  - c. Java 标识符可以以数字开头。
  - d. 取模运算符的操作数必须是整数。
  - e. 如果 a 的值为 4，b 的值为 3，则执行语句 a = b; 后，b 的值仍为 3。
  - f. 在输出语句中，换行字符可以是字符串的一部分。
  - g. 以下是一个合法的 Java 程序：

```java
public class JavaProgram
{
   public static void main(String[] args)
   {
   }
}
```

  - h. 在混合表达式中，所有操作数都转换为浮点数。
  - i. 假设 x = 5。执行语句 y = x++; 后，y 为 5，x 为 6。
  - j. 假设 a = 5。执行语句 +=a; 后，a 的值仍为 5，因为表达式的值未保存在另一个变量中。

- 2. 以下哪些是有效的 Java 标识符？
  - a. myFirstProgram
  - b. MIX-UP
  - c. JavaProgram2
  - d. quiz7
  - e. ProgrammingLecture2
  - f. 1footEquals12Inches
  - g. Mike'sFirstAttempt
  - h. Update Grade
  - i. 4th
  - j. New_Student

- 3. 以下哪项是 Java 中的保留字？
  - a. int
  - b. INT
  - c. Char
  - d. CHAR

- 4. 关键字与用户定义标识符有什么区别？

