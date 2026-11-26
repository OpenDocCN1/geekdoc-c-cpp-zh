


| 操作数 | NOT（操作数）的结果 |
|---|---|
| false | true |
| true | false |

其他运算符，例如 AND、OR 和 XOR，需要两个操作数。仅当每个操作数都求值为 true 时，逻辑 AND 运算才求值为 true。表 5.3 演示了逻辑 AND 运算的工作方式。

### 表 5.3 逻辑 AND 运算的真值表

| 操作数 1 | 操作数 2 | 操作数 1 AND 操作数 2 的结果 |
|---|---|---|
| false | false | false |
| true | false | false |
| false | true | false |
| true | true | true |

逻辑 AND 运算由运算符 && 支持。

当至少一个操作数求值为 true 时，逻辑 OR 运算求值为 true，如表 5.4 所示。

### 表 5.4 逻辑 OR 运算的真值表

| 操作数 1 | 操作数 2 | 操作数 1 OR 操作数 2 的结果 |
|---|---|---|
| false | false | false |
| true | false | true |
| false | true | true |
| true | true | true |

逻辑 OR 运算由运算符 || 支持。

异或（缩写为 XOR）运算与逻辑 OR 略有不同，因为它仅在任一操作数（但不是两者）为 true 时才求值为 true，如表 5.5 所示。

### 表 5.5 逻辑 XOR 运算的真值表

| 操作数 1 | 操作数 2 | 操作数 1 XOR 操作数 2 的结果 |
|---|---|---|
| false | false | false |
| true | false | true |
| false | true | true |
| true | true | false |

C++ 以运算符 ^ 的形式提供按位异或。该运算符有助于对操作数的位执行异或运算生成的结果进行求值。

## 使用 C++ 逻辑运算符 NOT (!)、AND (&&) 和 OR (||)

考虑以下语句：

- "如果下雨 且 没有公交车，我无法去上班。"
- "如果有大幅折扣 或者 我获得了创纪录的奖金，我可以买那辆车。"

在编程中，你需要这样的逻辑结构，其中两个操作的结果在逻辑上下文中用于决定程序的未来流程。C++ 提供了逻辑 AND 和 OR 运算符，你可以在条件语句中使用它们来有条件地更改程序的流程。

清单 5.5 演示了逻辑 AND 和逻辑 OR 运算符的工作原理。

### 输入

### 清单 5.5 分析逻辑 AND (&&) 和逻辑 OR (||)

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:     cout << "Enter true(1) or false(0) for two operands:" << endl;
6:     bool op1 = false, op2 = false;
7:     cin >> op1;
8:     cin >> op2;
9:
10:    cout << op1 << " AND " << op2 << " = " << (op1 && op2) << endl;
11:    cout << op1 << " OR " << op2 << " = " << (op1 || op2) << endl;
12:
13:    return 0;
14: }
```

### 输出

### 第一次运行：

```
Enter true(1) or false(0) for two operands:
1
0
1 AND 0 = 0
1 OR 0 = 1
```

### 下一次运行：

```
Enter true(1) or false(0) for two operands:
1
1
1 AND 1 = 1
1 OR 1 = 1
```

### 分析

该程序在第 10 行和第 11 行演示了逻辑运算符 AND 和 OR 的用法和功能。该程序未展示的是如何在决策中使用它们。
清单 5.6 显示了一个程序，该程序根据变量中包含的值执行不同的代码行。它使用条件语句处理和逻辑运算符来确定要执行哪些语句。

### 输入

### 清单 5.6 用于决策的 if 语句中的逻辑 NOT (!) 和逻辑 AND (&&) 运算符

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:    cout << "Use boolean values(0 / 1) to answer" << endl;
6:    cout << "Is it raining? ";
7:    bool isRaining = false;
8:    cin >> isRaining;
9:
10:   cout << "Do you have buses on the streets? ";
11:   bool busesFly = false;
12:   cin >> busesFly;
13:
14:   // Conditional statement uses logical AND and NOT
15:   if (isRaining && !busesFly)
16:     cout << "You cannot go to work" << endl;
17:   else
18:     cout << "You can go to work" << endl;
19:
20:   if (isRaining && busesFly)
21:     cout << "Take an umbrella" << endl;
22:
23:   if ((!isRaining) && busesFly)
24:     cout << "Enjoy the sun and have a nice day" << endl;
25:
26:   return 0;
27: }
```

### 输出

### 第一次运行：

```
Use boolean values(0 / 1) to answer
Is it raining? 1
Do you have buses on the streets? 1
You can go to work
Take an umbrella

Next run:
Use boolean values(0 / 1) to answer
Is it raining? 1
Do you have buses on the streets? 0
You can go to work

Last run:
Use boolean values(0 / 1) to answer
Is it raining? 0
Do you have buses on the streets? 1
You can go to work
Enjoy the sun and have a nice day
```

### 分析

清单 5.6 中的程序显示了使用 `if` 构造的条件语句，该构造尚未向你介绍。目前，你可以尝试通过与输出对照来理解此构造的行为。第 15 行包含逻辑表达式 `isRaining && !busesFly`，可读作“下雨 且 无公交车”。这使用逻辑 AND 运算符来连接公交车的缺失（通过对公交车存在状态进行逻辑 NOT 指示）与雨的存在。

> **注意**
> 
> 如果你想了解有关帮助条件执行的 `if` 构造的更多信息，可以快速访问第 6 课。

清单 5.7 使用逻辑 NOT (!) 和 OR (||) 运算符来演示条件处理。

### 输入

### 清单 5.7 使用逻辑 NOT 和逻辑 OR 运算符来帮助决定是否可以购买梦想中的汽车

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:   cout << "Answer questions with 0 or 1" << endl;
6:   cout << "Is there a discount on your favorite car? ";
7:   bool onDiscount = false;
8:   cin >> onDiscount;
9:
10:   cout << "Did you get a fantastic bonus? ";
11:   bool fantasticBonus = false;
12:   cin >> fantasticBonus;
13:
14:   if (onDiscount || fantasticBonus)
15:     cout << "Congratulations, you can buy that car!" << endl;
16:   else
17:     cout << "Sorry, waiting a while is a good idea" << endl;
18:
19:   if (!onDiscount)
20:     cout << "Car not on discount" << endl;
21:
22:   return 0;
23: }
```

### 输出

### 第一次运行：
用 0 或 1 回答问题
你喜欢的汽车有折扣吗？ 0
你得到了惊人的奖金吗？ 1
恭喜，你可以买那辆车了！
汽车未打折

### 下一次运行：
用 0 或 1 回答问题
你喜欢的汽车有折扣吗？ 0
你得到了惊人的奖金吗？ 0
抱歉，等待一段时间是个好主意
汽车未打折

### 最后一次运行：
用 0 或 1 回答问题
你喜欢的汽车有折扣吗？ 1
你得到了惊人的奖金吗？ 1
恭喜，你可以买那辆车了！

### 分析

该程序建议在你获得折扣或获得了惊人的奖金（或两者皆有）时购买汽车。否则，它建议等待。第 14 行使用 `if` 构造，后跟第 16 行的相应 `else`。当条件 `(onDiscount || fantasticBonus)` 求值为 `true` 时，`if` 构造执行第 15 行的以下语句。该表达式包含逻辑 OR 运算符，如果你喜欢的汽车有折扣或你收到了惊人的奖金，则求值为 `true`。当表达式求值为 `false` 时，将执行第 17 行 `else` 后的语句。该清单在第 19 行使用逻辑 NOT 操作来提醒你汽车未打折。

## 按位 NOT (~)、AND (&)、OR (|) 和 XOR (^) 运算符

逻辑运算符与按位运算符之间的区别在于，按位运算符不像逻辑运算符那样返回布尔结果 `true` 或 `false`。相反，它们在位级别工作，返回修改操作数中各个位的结果。C++ 允许你以按位模式执行 NOT、OR、AND 和异或（即 XOR）等操作，在此模式下，你可以通过使用 `~` 对各个位取反、使用 `|` 对各个位进行 OR 操作、使用 `&` 对各个位进行 AND 操作、使用 `^` 对各个位进行 XOR 操作来操纵各个位。后三种操作是针对你选择的一个数字（通常是位掩码）执行的。

### 输入

### 清单 5.8 使用按位运算符对整数中的各个位执行 NOT、AND、OR 和 XOR

```
0: #include <iostream>
1: #include <bitset>
2: using namespace std;
3:
4: int main()
5: {
6:     cout << "Enter a number (0 - 255) : ";
7:     unsigned short inputNum = 0;
8:     cin >> inputNum;
9:
10:    bitset<8> inputBits (inputNum);
11:    cout << inputNum << " in binary is " << inputBits << endl;
12:
13:    bitset<8> bitwiseNOT = (~inputNum);
14:    cout << "~Bitwise NOT ~" << endl;
15:    cout << " inputBits " << " = " << bitwiseNOT << endl;
16:
17:    cout << "Bitwise AND, & with 0001111" << endl;
18:    bitset<8> bitwiseAND = (0x0F & inputNum); // 0x0F is hex for 0001111
19:    cout << "0001111 & " << inputBits << " = " << bitwiseAND << endl;
```

