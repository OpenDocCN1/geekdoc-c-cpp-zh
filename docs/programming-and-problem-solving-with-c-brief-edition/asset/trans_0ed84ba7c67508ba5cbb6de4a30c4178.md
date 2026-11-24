

## Summary

使用逻辑表达式是在程序运行时提问的一种方式。程序对每个逻辑表达式求值，如果表达式为真则产生值 true，如果表达式不为真则产生值 false。

If 语句允许你根据逻辑表达式的值在程序中选择不同的路径。If-Then-Else 语句用于在两种行动方案之间进行选择；If-Then 语句用于选择是否采取特定的行动方案。If-Then 或 If-Then-Else 的分支可以是任何语句，简单或复合。它们甚至可以是其他 If 语句。

算法走查要求我们为算法中的每个模块定义前置条件和后置条件。然后我们需要验证这些断言在每个模块的开始和结束时都为真。通过在问题解决阶段测试我们的设计，我们可以消除在实现阶段可能更难检测到的错误。

执行跟踪是在进入实现阶段后查找程序错误的一种方法。在运行程序之前跟踪程序是个好主意，这样你就有了一些示例结果，可以用来检查程序的输出。书面测试计划是任何程序开发工作的重要组成部分。

## Quick Check Answers

- 5.1.1 它允许计算机根据对某些条件的测试在替代行动方案之间进行选择。5.1.2 程序中语句执行的顺序。5.1.3 顺序 5.1.4 选择或分支控制结构。5.2.1 true 和 false。5.2.2 temperature > 32 5.2.3 5.2.4 逻辑值和逻辑运算。5.2.5 x = 1, y = 5

- 5.3.1 if (temperature > 32)
  cout << "Above freezing.";

- 5.3.2 if (temperature > 32 && temperature < 212 && fahrenheit)
  cout << "In range.";
- 5.3.3 因为只有一个分支可以根据情况选择执行其中任何一个。5.3.4 它必须求值为 bool 数据类型。

- 5.4.1 它允许计算机在任意数量的替代行动方案中进行选择。

- 5.4.2 if (temperature < 32)
  cout << "Below freezing.";
  else if (temperature == 32)
  cout << "Freezing.";
  else if (temperature < 212)
  cout << "Above freezing and below boiling.";
  else
  cout << "Boiling and above.";

- 5.4.3 cout << "Boiling and above.";

- 嵌套控制结构。5.4.4 多分支 5.4.5 悬空 else 问题。

- 5.5.1 temperature > 32 && temperature < 212 && fahrenheit

- 5.5.2 &&, ||, ! 5.5.3 (a == b || b == c > d) 5.5.4 failed | grade <= 50.0); 5.5.5 从左到右

- 5.5.6 >> & 28 x &= 1 5.6.1 if (cin). 5.6.2 测试流的状态 5.6.3 你的程序将安静地继续执行并忽略对文件的任何输入/输出操作。

## Exam Preparation Exercises

- 1. 定义术语"控制流"。

- 2. 值 true 和 false 是 C++ 中的关键字。正确还是错误？

- 3. C++ 中的"大于或等于"运算符写作 =>。正确还是错误？

- 4. 为什么 'A' < 'B' 和 'a' < 'b' 都为真，但 'a' < 'B' 为假？

- 5. 如果 int1 的值为 12，int2 的值为 18，int3 的值为 21，那么下列每个布尔表达式的结果是什么？
  a. int1 < int2 && int2 < int3
  b. int1 < int3 || int3 < int2
  c. int1 <= int2 - 6
  d. int2 <= int1 + 5 || int3 >= int2 + 5
  e. !(int1 < 30)
  f. !(int2 == int1 && int3 == int1)
  g. !(int1 > 25) && !(int2 < 17)

- 6. 如果 string1 的值为 "miniscule"，string2 的值为 "minimum"，string3 的值为 "miniature"，那么下列每个表达式的结果是什么？
  a. string1 > string2
  b. string1 > string2 && string2 > string3
  c. string1.substr(0, 4) == string2.substr(0, 4)
  d. string1 > "maximum"
  e. string3.substr(0, 4) == "mini" || string1 == string2
  f. string3.length() > string1.length() && string1 > string3
  g. !(string1.substr(8, 1) == string3.substr(8, 1)) && string1.length() == 9

- 7. 为什么下列表达式在 someInt 的值为 0 时不会导致除以零错误？
  someInt != 0 && 5/someInt > 10

- 8. 布尔运算符的优先级低于算术运算符，除了 ! 运算符，它与一元减号具有相同的优先级。正确还是错误？

- 9. 我们在 If 语句中将逻辑表达式括在括号里只是为了使代码更易读。C++ 不要求括号。正确还是错误？

- 10. 当 someInt 的值为 77 时，下列 If 语句做什么？
  if (someInt <= 44) || (someInt - 37 < 40)
      cout << "The data is within range.";
  else
      cout << "The data doesn't make sense.";

- 11. 当 string1 的值为 "The" 时，下列 If 语句做什么？
  if (string1.length() == 3 && string1.substr(0, 1) == "T")
      cout << "The word may be \"The\"";
  else
  {
      string1 = "The";
      cout << "The word is now \"The\"";
  }

- 12. 当 float1 的值为 3.15 时，下列 If 语句做什么？
  if (fabs(float1 - 3.14) < 0.0000001)
  {
      cout << "The area of the circle of radius 6.0 "
      << "is approximately." << endl;
      cout << 6.0 * 6.0 * float1;
  }

- 13. 为什么下列 If 语句无论 someInt 的值如何都始终输出 "false"？
  ```
  if (someInt = 0)
     cout << "true";
  else
     cout << "false";
  ```

- 14. 当 score 的值为 85 时，下列代码段输出什么？
  ```
  if (score < 50)
     cout << "Failing";
  else if (score < 60)
     cout << "Below average";
  else if (score < 70)
     cout << "Average";
  else if (score < 80)
     cout << "Above average";
  else if (score < 90)
     cout << "Very good";
  else if (score < 100)
     cout << "Excellent";
  ```

- 15. 当 score 的值为 85 时，下列代码段输出什么？
  ```
  if (score < 50)
     cout << "Failing";
  if (score < 60)
     cout << "Below average";
  if (score < 70)
     cout << "Average";
  if (score < 80)
     cout << "Above average";
  if (score < 90)
     cout << "Very good";
  if (score < 100)
     cout << "Excellent";
  ```

- 16. 如何修复带有悬空 else 的嵌套 If 语句？

- 17. 如果你想在文件 inData 处于失败状态时执行 If 语句的 then 子句，你会如何在 If 语句中编写布尔表达式？

- 18. 我们嵌套 if 语句的深度有限制吗？

## Programming Warm-Up Exercises

- 1. 编写一个布尔表达式，当布尔变量 moon 的值为 "blue" 或 "Blue" 时为真。

- 2. 编写一个布尔表达式，当 inFile1 和 inFile2 都处于失败状态时为真。

- 3. 编写一个分支语句，如果名为 inFile 的文件不处于失败状态，则从中读取到名为 someString 的字符串变量。

- 4. 编写一个分支语句来测试一个日期是否在另一个日期之前。日期存储为表示月、日和年的整数。两个日期的变量分别称为 month1, day1, year1, month2, day2, year2。该语句应根据测试结果输出适当的消息。例如：
  12/21/01 在 1/27/05 之前
  或
  7/14/04 不在 7/14/04 之前

- 5. 将你为练习 4 编写的分支语句更改为，当第一个日期不在第二个日期之前时，除了打印消息外，还将第一个日期设置为等于第二个日期。

- 6. 编写一个布尔表达式，当布尔变量 bool1 或 bool2 中的任意一个为真时为真，但当两者都为真或两者都为假时为假。

- 7. 编写一个分支语句来测试 score 是否在 0 到 100 的范围内，如果不在该范围内，则输出错误消息。

- 8. 将你为练习 7 编写的分支语句更改为，当 score 在适当范围内时，将 score 添加到名为 scoreTotal 的运行总计变量，并递增名为 scoreCount 的计数器。

- 9. 编写一个代码段，从两个文件 infile1 和 infile2 中各读取一个 int 值。如果两个文件都不处于失败状态，程序将两个值中较小的一个写入名为 outfile 的文件，并从具有较小值的文件中读取另一个值。如果任一文件处于失败状态，则将不处于失败状态的文件中的值写入 outfile。如果两个文件都处于失败状态，则向 cout 输出错误消息。int 值可以输入到变量 value1 和 value2 中。

- 10. 将以下一系列 If-Then 语句更改为嵌套 If-Else-If 结构。
  ```
  if (score > 100)
     cout << "Duffer.";
  if (score == 100 && score > 80)
     cout << "Weekend regular.";
  if (score == 80 && score > 72)
     cout << "Competitive player.";
  if (score == 72 && score > 68)
     cout << "Tour pro.";
  if (score == 68)
     cout << "Time to go on tour!";
  ```

- 11. 编写一个 If 结构，输出三个值 count1, count2 和 count3 中的最小值。如果多个变量具有相同的最小值，则输出该值的次数等于它在这些变量中出现的次数。

- 12. 以下程序段本不应打印任何内容，却输出了第一条错误消息 "Error in maximum: 100"。哪里出了问题，你将如何纠正？为什么代码不输出两条错误消息？
  ```
  maximum = 75;
  minimum = 25;
  if (maximum = 100)
     cout << "Error in maximum: " << maximum << endl;
  if (minimum = 0)
     cout << "Error in minimum: " << minimum << endl;
  ```

