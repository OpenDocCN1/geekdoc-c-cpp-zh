

## 复习题

- 1. 执行中的程序中出现的任何错误状况或意外行为都称为 _______。
  - a. 异常
  - b. 反常
  - c. 排除
  - d. 遗漏

- 2. 以下哪项不被视为 C# 异常？
  - a. 你的程序要求用户输入一个数字，但用户输入了一个字符。
  - b. 你尝试执行一个 C# 程序，但未安装 C# 编译器。
  - c. 你尝试使用过大的下标访问数组。
  - d. 你计算出的值对于答案的变量类型来说太大。

- 3. 你将使用的大多数异常都派生自三个类：_______。
  - a. Object、ObjectException 和 ObjectApplicationException
  - b. Exception、SystemException 和 ApplicationException
  - c. FormatException、ApplicationException 和 IOException
  - d. SystemException、IOException 和 FormatException

- 4. 异常可以 _______。
  - a. 由 C# 自动生成
  - b. 由程序创建
  - c. 两者皆可
  - d. 都不是

- 5. 当程序创建一个异常时，你__________。
  - a. 必须处理它
  - b. 可以处理它
  - c. 不得处理它
  - d. 都不是；程序不能创建异常

- 6. 不使用面向对象技术，______________。
  - a. 不存在错误情况
  - b. 你无法管理错误情况
  - c. 你可以管理错误情况，但非常困难
  - d. 你可以管理错误情况

- 7. 在面向对象术语中，你____________ 一个可能无法正确完成的过程。
  - a. 绕过
  - b. 企图
  - c. 捕获
  - d. 尝试

- 8. 在面向对象术语中，检测到错误状况的方法会______________ 一个异常。
  - a. 抛出
  - b. 捕获
  - c. 尝试
  - d. 发掘

- 9. 当你编写一段可能出错的代码，并且希望在出错时抛出异常时，你将代码放在一个 ____________ 块中。
  - a. catch
  - b. 盲目
  - c. 系统
  - d. try

- 10. 当其 try 块 _______ 时，catch 块会执行。
  - a. 完成
  - b. 抛出任何异常
  - c. 抛出可接受类型的异常
  - d. 在不抛出任何内容的情况下完成

- 11. 以下哪个 catch 块会捕获任何异常？
  - a. catch(Any e) {}
  - b. catch(Exception e) {}
  - c. catch(e) {}
  - d. 以上全部都会捕获任何异常。

- 12. 在标头为 catch(Exception error) 的 catch 块中，以下哪项是有效的？
  - a. Console.WriteLine(error.ToString());
  - b. Console.WriteLine(error.Message);
  - c. return(error.ToString());
  - d. 以上两项

- 13. 你可以在 try 块中放置 _______ 条语句。
  - a. 零条
  - b. 一条
  - c. 两条
  - d. 任意数量的

- 14. 在同一方法中，可能有多少个 catch 块跟在 try 块之后？
  - a. 只能有一个
  - b. 任意数量，只要大于零
  - c. 任意数量，只要大于一
  - d. 任意数量，包括零或一个

- 15. 考虑以下 try 块。如果 x 为 15，当此代码完成时，a 的值是多少？

```
try
{
    a = 99;
    if(x > 10)
    throw(new Exception());
    a = 0;
    ++a;
}
```

  - a. 0
  - b. 1
  - c. 99
  - d. 未定义

- 16. 考虑以下 catch 块。变量 b 已初始化为 0。如果在紧接此 catch 块之前的 try 块中发生 DivideByZeroException，当此代码完成时，b 的值是多少？

```
catch(DivideByZeroException e)
{
    ++b;
}
catch(Exception e)
{
    ++b;
}
```

  - a. 0
  - b. 1
  - c. 2
  - d. 3

- 17. 考虑以下 catch 块。变量 c 已初始化为 0。如果在紧接此 catch 块之前的 try 块中发生 IndexOutOfRangeException，当此代码完成时，c 的值是多少？

```
catch(IndexOutOfRangeException e)
{
    ++c;
}
catch(Exception e)
{
    ++c;
}
finally
{
    ++c;
}
```

  - a. 0
  - b. 1
  - c. 2
  - d. 3

- 18. 如果你的程序抛出 IndexOutOfRangeException，而唯一可用的 catch 块捕获的是 Exception，________。
  - a. 会自动生成一个 IndexOutOfRangeException catch 块
  - b. Exception catch 块会执行
  - c. Exception catch 块会被跳过
  - d. IndexOutOfRangeException 会被抛给操作系统

- 19. 当你设计可能导致异常的自定义类，并且其他类将作为客户端使用你的类时，你通常应该创建方法来 ____________。
  - a. 既不抛出也不处理异常
  - b. 抛出异常但不处理它们
  - c. 处理异常但不抛出它们
  - d. 既抛出又处理异常

- 20. 当你创建自己的异常时，你应该扩展 ____________ 类。
  - a. SystemException
  - b. PersonalException
  - c. OverloadedException
  - d. Exception

## 练习

你的教师可能会要求你将这些练习中描述的程序创建为基于控制台或 GUI 的应用程序。

- 1. 编写一个程序，声明一个包含五个整数的数组并在数组中存储五个值。编写一个 try 块，在其中放置一个循环，尝试访问数组的每个元素，并将下标从 0 递增到 10。创建一个 catch 块来捕获最终的 IndexOutOfRangeException；在该块中，在屏幕上显示 “Now you’ve gone too far.”。将文件另存为 GoTooFar.cs。

- 2. a. Convert.ToInt32() 方法需要一个可转换为 int 的字符串参数。编写一个程序，提示用户输入库存号和订购数量。接受用户输入的字符串并将其转换为整数。捕获当用户对任一字段输入非整数数据时抛出的异常。在 catch 块中，显示错误消息，并将库存号和数量值都设置为 0。将文件另存为 PlacingOrder.cs。

  b. 修改 PlacingOrder 应用程序，使数据输入在 DataEntry() 函数中执行，该函数接受一个字符串参数作为提示。该函数提示用户，从键盘读取一个值，尝试将其转换为整数，然后返回该整数。如果遇到异常，该函数应返回 0。将文件另存为 PlacingOrder2.cs。

- 3. ArgumentException 是一个派生自 Exception 的现有类；当方法的一个或多个参数不在预期范围内时，你使用它。创建一个名为 CarInsurance 的类，包含可存储驾驶员年龄和居住州的变量。在类中，创建一个接受这两个输入值并计算保费的方法。伊利诺伊州（IL）居民的保费基价为 $100，威斯康星州（WI）居民为 $50。此外，每位驾驶员需支付 $3 乘以 (100 减去其年龄) 的值。如果驾驶员年龄小于 16 岁、大于 80 岁，或不是伊利诺伊州或威斯康星州居民，则从方法中抛出 ArgumentException。在 CarInsurance 类的 Main() 方法中，尝试提示用户输入每个值的代码。如果用户对年龄输入了非数值，则捕获 FormatException 并显示错误消息。调用计算保费的方法并捕获潜在的 ArgumentException 对象。将文件另存为 CarInsurance.cs。

- 4. Math 类包含一个名为 Sqrt() 的静态方法，该方法接受一个 double 并返回该参数的平方根。编写一个程序，声明两个 double 变量：number 和 sqrt。从用户处接受 number 的输入值。如果输入值无法转换为 double，则通过显示消息 “The input should be a number.” 并将 sqrt 变量设置为 0 来处理抛出的 FormatException。如果未抛出 FormatException，则测试输入 number 的值。如果它是负数，则抛出一个新的 ApplicationException，向其传递消息 “Number can’t be negative.”，并再次将 sqrt 设置为 0。如果 number 不是负数，则将其传递给 Math.Sqrt() 方法，将平方根返回给 sqrt 变量。作为程序的最后一条语句，显示 sqrt 的值。将文件另存为 FindSquareRoot.cs。

- 5. a. 创建一个包含两个字段的 Employee 类：IDNum 和 hourlyWage。Employee 构造函数要求两个字段都有值。在构造时，如果 hourlyWage 小于 6.00 或大于 50.00，则抛出 ArgumentException。编写一个程序，一次创建至少三个 Employee，其 hourlyWage 分别高于、低于和在允许范围内。在每次实例化尝试后立即处理任何抛出的异常，方法是显示错误消息。将文件另存为 EmployeeExceptionDemo.cs。

  b. 使用练习 5a 中创建的 Employee 类，编写一个应用程序，创建一个包含五个 Employee 的数组。提示用户输入每个 Employee 的每个字段的值。如果用户输入不当或无效的数据，则通过将 Employee 的 ID 号设置为 999 并将 Employee 的薪资率设置为 $6.00 最低值来处理任何抛出的异常。在程序结束时，显示所有输入的（以及可能已更正的）记录。将文件另存为 EmployeeExceptionDemo2.cs。

- 6. a. Peterman 出版社决定，任何出版图书的每页成本不得超过 10 美分。创建一个 BookException 类，其构造函数需要三个参数：一个字符串图书标题、一个 double 价格和一个 int 页数。当图书不符合价格与页数比率时，创建一条传递给 Exception 类构造函数的错误消息，用于 Message 属性。例如，错误消息可能是：For Goodnight Moon, ratio is invalid. ...price is $12.99 for 25 pages.

