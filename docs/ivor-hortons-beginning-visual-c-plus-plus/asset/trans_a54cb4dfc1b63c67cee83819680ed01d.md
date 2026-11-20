

```
value *= number(str, ++index); // multiply by next number
else if(*(str + index) == '/') // If it's divide,
    value /= number(str, ++index); // divide by next number
else
    break;
}
return value; // We've finished, so return what we've got
}
code snippet Ex6_10.cpp
```

## 函数的工作原理

首先，你声明一个局部 double 变量 value，用于累积当前项的值。因为一项必须至少包含一个数字，所以函数中的第一个操作是通过调用 number() 函数获取第一个数字的值，并将结果存储在 value 中。你隐式地假设 number() 函数接受字符串和指向字符串中位置的索引作为参数，并返回找到的数字的值。因为 number() 函数还必须将字符串的索引更新到找到的数字之后的位置，所以在定义该函数时，你再次将第二个参数指定为引用。

term() 函数的其余部分是一个 while 循环，只要下一个字符是 '*' 或 '/' 就会继续。在循环中，如果当前位置找到的字符是 '*'，则递增变量 index 以将其定位到下一个数字的开头，调用 number() 函数获取下一个数字的值，然后将 value 的内容乘以返回的值。以类似的方式，如果当前字符是 '/'，则递增 index 变量，并用 number() 返回的值除以 value 的内容。因为 number() 函数会自动将变量 index 的值更改为找到的数字之后的字符，所以 index 已经设置为在下一次迭代中选择字符串中的下一个可用字符。

当找到的字符不是乘法或除法运算符时，循环终止，此时存储在变量 value 中的当前项累积值将返回给调用程序。

## 分析数字

根据你在 term() 函数中使用 number() 函数的方式，你需要使用以下原型声明它：

```
double number(char* str, int& index); // Function to recognize a number
```

将第二个参数指定为引用，允许函数直接更新调用程序中的参数，这正是你所需要的。

在这里，你可以使用标准 C++ 库中提供的一个函数。`cctype` 头文件提供了一系列用于测试单个字符的函数的定义。这些函数返回 `int` 类型的值，其中非零值对应 `true`，零对应 `false`。下表显示了其中四个函数：

| 函数 | 描述 |
| :--- | :--- |
| `int isalpha(int c)` | 如果参数是字母，则返回非零值；否则，返回 0。 |
| `int isupper(int c)` | 如果参数是大写字母，则返回非零值；否则，返回 0。 |
| `int islower(int c)` | 如果参数是小写字母，则返回非零值；否则，返回 0。 |
| `int isdigit(int c)` | 如果参数是数字，则返回非零值；否则，返回 0。 |

> 注意 <cctype> 提供了许多其他函数，但我不会逐一详述。如果你感兴趣，可以在 Visual C++ 2010 帮助中查找它们。搜索 "is routines" 应该能找到它们。

在程序中，你只需要上面显示的最后一个函数。请记住，`isdigit()` 测试的是一个字符，例如字符 '9'（十进制表示法中的 ASCII 字符 57），而不是数字 9，因为输入是一个字符串。

你可以按如下方式定义 `number()` 函数：

```
// Function to recognize a number in a string
double number(char* str, int& index)
{
    double value(0.0);     // Store the resulting value

    // There must be at least one digit...
    if(!isdigit(*(str + index)))
    {
        // There's no digits so input is junk...
        cout << endl
             << "Arrrghh!!! There's an error"
             << endl;
        exit(1);
    }

    while(isdigit(*(str + index)))    // Loop accumulating leading digits
        value = 10*value + (*(str + index++) - '0');

    if(*(str + index) != '.')         // Not a digit when we get to here
        // so check for decimal point
        return value;                       // and if not, return value

    double factor(1.0);                 // Factor for decimal places
    while(isdigit(*(str + index)))   // Loop as long as we have digits
    {
        factor *= 0.1;                  // Decrease factor by factor of 10
        value = value + (*(str + index) - '0')*factor; // Add decimal place
    }

    return value;                       // On loop exit we are done
}
code snippet Ex6_10.cpp
```

## 函数的工作原理

你将局部变量 `value` 声明为 `double` 类型，用于保存找到的数字的值。你将其初始化为 0.0，因为你在遍历过程中会逐个累加数字的值。为了使数字有效，必须始终至少存在一个数字，因此第一步是验证这一点。如果没有初始数字，则输入格式不正确，因此在发出消息后终止程序。

由于字符串中的数字是一系列作为 ASCII 字符的数字，该函数会逐个遍历字符串，按位累加数字的值。这分为两个阶段——第一阶段累加小数点之前的数字；然后，如果找到小数点，第二阶段累加其后的数字。

第一步是在 `while` 循环中完成，只要变量 `index` 当前选择的字符是数字，循环就会继续。数字的值在循环语句中被提取并添加到变量 `value` 中：

```
value = 10*value + (*(str + index++) - '0');
```

这种构造方式需要仔细审视。数字字符的 ASCII 值介于 48（对应数字 0）和 57（对应数字 9）之间。因此，如果从数字的代码中减去 '0' 的 ASCII 代码，就可以将其转换为 0 到 9 之间的等效数字值。你在子表达式 `*(str + index++) - '0'` 周围加了括号；这些括号并非必需，但它们能让过程更清晰一些。变量 `value` 的内容会乘以 10，以便在添加数字值之前将值向左移动一位小数，因为你是从左到右查找数字——也就是说，最高位数字优先。该过程如图 6-6 所示。

一旦遇到非数字的字符，它要么是小数点，要么是其他字符。如果不是小数点，则处理完成，因此将变量 `value` 的当前内容返回给调用程序。如果是小数点，则在第二个循环中累加对应数字小数部分的数字。在这个循环中，你使用初始值为 1.0 的 `factor` 变量来设置当前数字的小数位，因此每找到一个数字，`factor` 就会乘以 0.1。因此，小数点后的第一个数字乘以 0.1，第二个乘以 0.01，第三个乘以 0.001，依此类推。该过程如图 6-7 所示。

数字中的数字
5 1 3
53 49 51

ASCII 代码的十进制值

初始 value = 0

第 1 位数字的值 = 10^0 * value + (53 - 48)
= 10^0 * 0 + 5
= 5.0

第 2 位数字的值 = 10^1 * value + (49 - 48)
= 10^1 * 5.0 + 1
= 51.0

第 3 位数字的值 = 10^2 * value + (51 - 48)
= 10^2 * 51.0 + 3
= 513.0

### 图 6-6

数字整数部分的数字
数字小数部分的数字
5 1 3 . 6 0 8
53 49 51 46 54 48 56

ASCII 代码的十进制值

小数点之前
value = 513.0
factor = 1.0

第 1 位数字 factor = 0.1 * factor
value = value + factor * (54 - 48)
= 513.0 + 0.1 * 6
= 513.6

第 2 位数字 factor = 0.1 * factor
value = value + factor * (48 - 48)
= 513.6 + 0.01 * 0
= 513.60

第 3 位数字 factor = 0.1 * factor
value = value + factor * (56 - 48)
= 513.60 + 0.001 * 8
= 513.608

### 图 6-7

