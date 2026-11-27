

```cpp
{
    cout << "You must earn at least $" << MIN_INCOME
         << " to qualify.\n";
}
return 0;
}
```

注意，变量的作用域仅限于定义它的块内部。在变量定义之前或块的右花括号之后，该变量均不可见。这对任何在一组花括号内定义的变量都适用。

> 注意：当程序运行并进入构成变量作用域的代码段时，就说该变量 *进入作用域*。这仅意味着变量现在可见，程序可以引用它。同样，当变量 *离开作用域* 时，它将不再可用。

## 同名变量

当一个块嵌套在另一个块内部时，内部块中定义的变量可能与外部块中定义的变量同名。但是，只要内部块中的变量可见，外部块中的变量就会被隐藏。程序 4-30 说明了这一点。

## 程序 4-30

```cpp
// This program uses two variables with the name number.
#include <iostream>
using namespace std;

int main()
{
   // Define a variable named number.
   int number;

   cout << "Enter a number greater than 0: ";
   cin >> number;
   if (number > 0)
   {
      int number; // Another variable named number.
      cout << "Now enter another number: ";
      cin >> number;
      cout << "The second number you entered was "
           << number << endl;
   }
   cout << "Your first number was " << number << endl;
   return 0;
}
```

### 程序输出（示例输入以粗体显示）

```
Enter a number greater than 0: 2 [Enter]
Now enter another number: 7 [Enter]
The second number you entered was 7
Your first number was 2
```

程序 4-30 有两个名为 number 的独立变量。内部块（属于 if 语句）中的 cin 和 cout 语句只能处理该块中定义的 number 变量。一旦程序离开该块，内部 number 变量就离开作用域，从而显露出外部 number 变量。

> > **警告！** 在嵌套块内定义变量完全可以接受，但你应避免给它们起与外部块中变量相同的名字。很容易将一个变量与另一个混淆。

案例研究：有关销售佣金案例研究，请参见本书配套网站 www.pearsonhighered.com/gaddis。

## 复习问题与练习

### 简答题

- 1. 描述 if/else if 语句与一系列 if 语句之间的区别。
- 2. 在 if/else if 语句中，尾随 else 的作用是什么？
- 3. 什么是标志，它是如何工作的？
- 4. if 语句可以测试关系表达式以外的表达式吗？请解释。
- 5. 简要描述 && 运算符的工作原理。
- 6. 简要描述 || 运算符的工作原理。
- 7. 为什么关系运算符被称为关系运算符？
- 8. 为什么大多数程序员会缩进决策结构中有条件执行的语句？

### 填空题

- 9. 使用大于、小于、大于等于、小于等于、等于运算符的表达式称为 ________ 表达式。
- 10. 关系表达式要么是 ________，要么是 ________。
- 11. 如果关系表达式为 ________，其值为 0；如果为 ________，其值为 1。
- 12. ________ 语句将值为 0 的表达式视为 ________。
- 13. if 语句将非零值的表达式视为 ________。
- 14. 为了让 if 语句有条件地执行一组语句，这些语句必须用一组 ________ 括起来。
- 15. 在 if/else 语句中，如果表达式为 ________，if 部分执行其语句或块；如果表达式为 ________，else 部分执行其语句或块。
- 16. if/else if 语句中的尾随 else 与 switch 语句中的 ________ 部分的目的相似。

- 17. if/else if 语句实际上是 ______ if 语句的一种形式。

- 18. 如果 ______ 逻辑运算符左侧的子表达式为假，则不会检查右侧子表达式。

- 19. 如果 ______ 逻辑运算符左侧的子表达式为真，则不会检查右侧子表达式。

- 20. ______ 逻辑运算符的优先级高于其他逻辑运算符。

- 21. 逻辑运算符具有 ______ 结合性。

- 22. 在测试数字是否在某个范围内时，______ 逻辑运算符效果最好。

- 23. 在测试数字是否在某个范围之外时，______ 逻辑运算符效果最好。

- 24. 具有 ______ 作用域的变量仅在程序执行包含该变量定义的块时才可见。

- 25. 使用 ______ 运算符来确定一个字符串对象是否大于另一个字符串对象。

- 26. 使用条件运算符的表达式称为 ______ 表达式。

- 27. switch 语句测试的表达式必须具有 ______ 值。

- 28. case 语句后面的表达式必须是 ______、______、______。

- 29. 如果缺少 ______ 语句，程序将“贯穿”case 部分。

- 30. 执行以下每条语句后，变量 t 中将存储什么值？
  - A) t = (12 > 1); ______
  - B) t = (2 < 0); ______
  - C) t = (5 == (3 * 2)); ______
  - D) t = (5 == 5); ______

### 算法工作台

- 31. 编写一个 if 语句，当 y 等于 0 时将 100 赋值给 x。

- 32. 编写一个 if/else 语句，当 y 等于 10 时将 0 赋值给 x，否则将 1 赋值给 x。

- 33. 使用以下图表，编写一个 if/else if 语句，根据 sales 的值将 .10、.15 或 .20 赋值给 commission。

| 销售额 | 佣金率 |
|---|---|
| 不超过 $10,000 | 10% |
| $10,000 到 $15,000 | 15% |
| 超过 $15,000 | 20% |

- 34. 编写一个 if 语句，当标志变量 minimum 被设置时，将变量 hours 设置为 10。

- 35. 编写嵌套 if 语句执行以下测试：如果 amount1 大于 10 且 amount2 小于 100，则显示两者中较大的一个。

- 36. 编写一个 if 语句，如果变量 grade 在 0 到 100 的范围内，则打印消息“数字有效”。

- 37. 编写一个 if 语句，如果变量 temperature 在 –50 到 150 的范围内，则打印消息“数字有效”。

- 38. 编写一个 if 语句，如果变量 hours 在 0 到 80 的范围之外，则打印消息“数字无效”。

- 39. 假设 str1 和 str2 是已用不同值初始化的字符串对象。编写一个 if/else 语句来比较这两个对象并显示字母顺序上最大的那个。

- 40. 将以下 if/else if 语句转换为 switch 语句：

```cpp
if ( choice == 1)
{
    cout << fixed << showpoint << setprecision(2);
}
else if ( choice == 2 || choice == 3)
{
    cout << fixed << showpoint << setprecision(4);
}
else if ( choice == 4)
{
    cout << fixed << showpoint << setprecision(6);
}
else
{
    cout << fixed << showpoint << setprecision(8);
}
```

- 41. 将条件表达式与执行相同操作的 if/else 语句匹配。

  - A) q = x < y ? a + b : x * 2;
  - B) q = x < y ? x * 2 : a + b;
  - C) x < y ? q = 0 : q = 1;

  ```
  ____ if (x < y)
      q = 0;
  else
      q = 1;
  ```

  ```
  ____ if (x < y)
      q = a + b;
  else
      q = x * 2;
  ```

  ```
  ____ if (x < y)
      q = x * 2;
  else
      q = a + b;
  ```

### 判断题

- 42. T F 在布尔表达式中，= 运算符和 == 运算符执行相同的操作。

- 43. T F 在内部块中定义的变量不能与外部块中定义的变量同名。

- 44. T F 有条件执行的语句应相对于 if 语句缩进一级。

- 45. T F 块中的所有行都应缩进一级。

- 46. T F 可以安全地假设所有未初始化的变量都自动以 0 作为其值。

- 47. T F 当 if 语句嵌套在另一个语句的 if 部分中时，只有在外部 if 的表达式为真时，内部 if 才会执行。

- 48. T F 当 if 语句嵌套在另一个语句的 else 部分中（如 if/else if）时，只有在外部 if 的表达式为真时，内部 if 才会执行。

- 49. T F 变量的作用域仅限于定义它的块。

- 50. T F 可以使用关系运算符比较字符串对象。

- 51. T F ! x || y 与 ( x > y ) || ( x < y ) 相同。

- 52. T F y < x 与 x >= y 相同。

- 53. T F x >= y 与 ( x > y && x = y) 相同。

假设变量 x = 5、y = 6 和 z = 8。请圈出 T 或 F 以指示以下每个条件是真还是假：

- 54. T F x == 5 || y > 3
- 55. T F 7 <= x && z > 4
- 56. T F 2 != y && z != 4
- 57. T F x >= 0 || x <= y

### 找出错误

以下每个程序都有错误。请尽可能多地找出错误。

```cpp
58. // This program averages 3 test scores.
// It uses the variable perfectScore as a flag.
#include <iostream>
using namespace std;

int main()
{
    cout << "Enter your 3 test scores and I will ";
    cout << "average them.";
    int score1, score2, score3;
    cin >> score1 >> score2 >> score3;
    double average;
    average = ( score1 + score2 + score3) / 3.0;
    if ( average == 100);
    perfectScore = true; // Set the flag variable
    cout << "Your average is " << average << endl;
    bool perfectScore;
    if ( perfectScore)
    {
        cout << "Congratulations!\n";
        cout << "That's a perfect score.\n";
        cout << "You deserve a pat on the back!\n";
        return 0;
    }
}
```

