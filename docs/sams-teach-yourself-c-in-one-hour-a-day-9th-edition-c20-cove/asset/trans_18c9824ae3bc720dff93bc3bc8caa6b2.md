
## 输出

```
Start value of integer being operated: 101
Result of Postfix Increment = 101
After Postfix Increment, startValue = 102
Result of Prefix Increment = 102
After Prefix Increment, startValue = 102
Result of Postfix Decrement = 101
After Postfix Decrement, startValue = 100
Result of Prefix Decrement = 100
After Prefix Decrement, startValue = 100
```

## 分析

结果表明，后缀运算符与前缀运算符不同之处在于，第 8 行和第 18 行中被赋值的左值包含递增或递减操作前整数的原始值。另一方面，第 13 行和第 23 行的前缀操作会导致左值被赋为递增或递减后的值。在选择运算符类型时，这是需要牢记的最重要区别。

请注意，在以下语句中，前缀或后缀运算符对程序输出没有区别：

```
startValue++; // Is the same as...
++startValue;
```

这是因为没有对初始值进行赋值，两种情况下的最终结果只是整数 startValue 被递增。

## 注意

你经常会听到这样的情况：出于性能更好的考虑，前缀递增或前缀递减运算符优于其后缀变体。也就是说，++startValue 优于 startValue++。

至少从理论上讲，这是正确的，因为使用后缀运算符时，编译器需要临时存储初始值，以防需要将其赋值。在这些情况下，对整数的性能影响可以忽略不计，但在某些类的情况下，这个论点可能有道理。然而，智能编译器可能会优化并减少上述差异。

## 相等运算符 (== 和 !=)

在采取行动之前，你通常需要检查某个条件是否满足或不满足。相等运算符 ==（操作数相等）和 !=（操作数不相等）正好可以帮助你完成此操作。

相等检查的结果是一个 bool 值——即 true 或 false：

```
int personAge = 20;
bool checkEquality = (personAge == 20); // true
bool checkInequality = (personAge != 100); // true

bool checkEqualityAgain = (personAge == 200); // false
bool checkInequalityAgain = (personAge != 20); // false
```

## 关系运算符

除了相等检查之外，你可能还想检查某个变量与某个值的不等关系。为此，C++ 包含关系运算符（参见表 5.1）。

### 表 5.1 关系运算符

| 运算符名称 | 描述 |
|---|---|
| 小于 (<) | 如果一个操作数小于另一个操作数 (`op1 < op2`)，则求值为 `true`；否则，求值为 `false` |
| 大于 (>) | 如果一个操作数大于另一个操作数 (`op1 > op2`)，则求值为 `true`；否则，求值为 `false` |
| 小于或等于 (<=) | 如果一个操作数小于或等于另一个操作数，则求值为 `true`；否则，求值为 `false` |
| 大于或等于 (>=) | 如果一个操作数大于或等于另一个操作数，则求值为 `true`；否则，求值为 `false` |

如表 5.1 所示，比较操作的结果始终是 `true` 或 `false`——换句话说，是一个 `bool`。以下示例代码说明了如何使用表 5.1 中介绍的关系运算符：

```
int personAge = 20;
bool checkLessThan = (personAge < 100); // true
bool checkGreaterThan = (personAge > 100); // false
bool checkLessThanEqualTo = (personAge <= 20); // true
bool checkGreaterThanEqualTo = (personAge >= 20); // true
bool checkGreaterThanEqualToAgain = (personAge >= 100); // false
```

### 输入

### 清单 5.3 演示相等和关系运算符

```
0: #include <iostream>
1: using namespace std;
2:
3:int main()
4: {
5:    cout << "Enter two integers:" << endl;
6:   int num1 = 0, num2 = 0;
7:   cin >> num1;
8:   cin >> num2;
9:
10:   bool isEqual = (num1 == num2);
11:   cout << "\nEquality test: " << isEqual << endl;
12:
13:   bool isInequal = (num1 != num2);
14:   cout << "\nInequality test: " << isInequal << endl;
15:
16:   bool isGT = (num1 > num2); // greater than
17:   cout << "\n" << num1 << " > " << num2 << " \n test: " << isGT << endl;
18:
19:   bool isLT = (num1 < num2); // lesser than
20:   cout << "\n" << num1 << " < " << num2 << " \n test: " << isLT << endl;
21:
22:   bool isGTE = (num1 >= num2); // greater than or equal to
23:   cout << "\n" << num1 << " >= " << num2 << " \n test: " << isGTE << endl;
24:
25:   bool isLTE = (num1 <= num2); // lesser than or equal to
26:   cout << "\n" << num1 << " <= " << num2 << " \n test: " << isLTE << endl;
27:
28:   return 0;
29: }
```

### 输出

```
First run:

Enter two integers:
365
-24
Equality test: 0
Inequality test: 1
365 > -24 test: 1
365 < -24 test: 0
365 >= -24 test: 1
365 <= -24 test: 0
```

```
Next run:
Enter two integers:
101
101
Equality test: 1
Inequality test: 0
101 > 101 test: 0
101 < 101 test: 0
101 >= 101 test: 1
101 <= 101 test: 1
```

### 分析

该程序显示各种操作的二进制结果，其中测试结果 0 表示 `false`，1 表示 `true`。请注意当提供的两个整数相同时的输出。运算符 `==`、`>=` 和 `<=` 产生相同的结果。

相等和关系运算符的输出是二进制的，这一特点使这些运算符非常适合用于辅助决策的语句中，以及用作循环条件表达式，以确保循环仅在条件求值为 `true` 时执行。你可以在第 6 课中了解更多关于条件执行和循环的内容。

> **注意**
> 清单 5.3 的输出将包含 `false` 的布尔值显示为 0。包含 `true` 的显示为 1。从编译器的角度来看，当表达式求值为 0 时，该表达式求值为 `false`。针对 `false` 的检查就是针对零的检查。求值为非零值的表达式被视为 `true`。

## C++20 三向比较运算符 (<=>)

三向比较运算符是 C++ 的一个现代新增特性。该运算符于 2020 年正式引入，运算符 `<=>` 比较两个操作数，并揭示一个是否小于另一个、一个是否大于另一个，或者两者是否相等，如下所示：

```
Type var1 = value1, var2 = value2;
auto resultOfComparison = var1 <=> var2;
```

在此示例中，

- 如果 resultOfComparison 小于零，则 var1 小于 var2。
- 如果 resultOfComparison 大于零，则 var1 大于 var2。
- 如果 resultOfComparison 为零，则 var1 等于 var2。

由于该运算符可用于模拟大于和小于比较，因此它被认为相当基础，并且其优先级高于各种关系运算符。

### 输入

### 清单 5.4 演示在比较数字时使用三向比较运算符 (<=>)

```
0: #include <iostream>
1: #include <compare>
2: using namespace std;
3:
4: int main()
5: {
6:   int num1, num2;
7:   cout << "Enter two integers" << endl;
8:   cin >> num1;
9:   cin >> num2;
10:
11:   auto resultofComparison = (num1 <=> num2); // introduced in C++20!
12:
13:   if (resultofComparison < 0)
14:     cout << "num1 is less than num2" << endl;
15:   else if (resultofComparison > 0)
16:     cout << "num1 is greater than num2" << endl;
17:   else // comparison evaluates to zero
18:     cout << "They're equal" << endl;
19:
20:   return 0;
21: }
```

### 输出

```
First run:
Enter two integers
101
-5
num1 is greater than num2
```

### 另一次运行：

```
Enter two integers
-5
10
num1 is less than num2
```

### 最后一次运行：

```
Enter two integers
2020
2020
They're equal
```

### 分析

请关注第 11 行，它使用了三向比较运算符 <=>。比较结果被赋给变量 resultOfComparison。你使用 auto 让编译器根据操作数的性质自动推断结果的类型。对于整数操作数（如本示例所示），编译器将操作结果存储在类型为 std::strong_ordering 的变量中。该示例演示了运算符 <=> 的一种用法如何产生结果，而否则在清单 5.3 中需要三个操作（<、> 和 ==）。

### 注意

某些编译器（截至撰写本文时，尤其是 clang++）在使用三向比较运算符 <=> 时要求你包含 <compare>，如清单 5.4 第 1 行所示。该头文件定义了返回类型 std::strong_ordering 或 std::partial_ordering。

### 提示

由于其外观，<=> 运算符非正式地被称为“太空船运算符”！

## 逻辑运算 NOT、AND、OR 和 XOR

逻辑 NOT 操作由运算符 ! 支持，并作用于单个操作数。表 5.2 是逻辑 NOT 操作的真值表，如预期，它只是反转提供的布尔标志。

### 表 5.2 逻辑 NOT 操作的真值表
