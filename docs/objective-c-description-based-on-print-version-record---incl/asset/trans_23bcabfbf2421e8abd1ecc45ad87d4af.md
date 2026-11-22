

- 3. 在 datatype.m 中，输入清单 1.8 所示的一行注释。
- 4. 保存 datatype.m。
- 5. 运行 datatype.m 程序，确认 Objective-C 忽略注释。

```
#include <stdio.h>
int main(void)
{
    /* Declare
     * the
     * variables.
     */
    char c = 'a';
    int i = 4;
    long l = 123454321; // A long value
    float f = 3.1415926;

    /* Display the results. */
    printf("The character is '%c'.\n", c);
    printf("The integer is %i.\n", i);
    printf("The long is %li.\n", l);
    printf("The float is %10.6f.\n", f);

    return 0;
}
```

### 清单 1.8 带有单行注释的 datatype.m 程序。

## 使用算术运算符

与大多数编程语言一样，Objective-C 自带算术运算符，可让你执行基本数学运算。这些运算符可让你对值进行加法、减法、乘法等运算（表 1.3）。

你可以将这些运算符与变量中的值一起使用，如下所示：

```
sum = operand1 + operand2;
```

我们将创建一个名为 operators.m 的程序来测试这些运算符。

- **提示**
- 如果你不熟悉取模运算符 %，它只是返回除法后的整数余数。例如，由于 10 除以 3 等于 3 余 1，因此 10 % 3 = 1。

### 表 1.3 Objective-C 算术运算符

| 运算符 | 功能 |
|---|---|
| + | 加法 |
| - | 减法 |
| / | 除法 |
| * | 乘法 |
| % | 取模 |

## 使用 Objective-C 算术运算符：

- 1. 创建一个名为 operators.m 的新程序。
- 2. 在 operators.m 中，输入清单 1.9 所示的代码。此代码声明两个操作数：x 和 y。
- 3. 添加代码以使用算术运算符（清单 1.10）。
- 4. 保存 operators.m。
- 5. 运行 operators.m 程序。你应该看到以下内容：

5 + 2 = 7.
5 - 2 = 3.
5 * 2 = 10.
5 / 2 = 2.5.

```
#include <stdio.h>

int main(void)
{
    float x = 5;
    float y = 2;

    printf ("%2.0f + %2.0f = %2.0f.\n",
    x, y, x + y);
    printf ("%2.0f - %2.0f = %2.0f.\n",
    x, y, x - y);
    printf ("%2.0f * %2.0f = %2.0f.\n",
    x, y, x * y);
    printf ("%2.0f / %2.0f = %2.1f.\n",
    x, y, x / y);

    return 0;
}
```

### 清单 1.9 启动 operators.m。

### 清单 1.10 使用算术运算符的 operators.m 程序。

## 使用赋值运算符

你已经看到，可以使用赋值运算符 = 将值赋给变量，如下所示：

```
x = 5;
```

你还可以将运算符与赋值运算符结合使用作为快捷方式。例如，你可以写

```
x = x + 5;
```

使用快捷赋值运算符 +=，如下所示：

```
x += 5;
```

## 使用 Objective-C 赋值运算符：

- 1. 创建一个名为 assignment.m 的新程序。
- 2. 在 assignment.m 中，输入清单 1.11 所示的代码。此代码声明两个变量：x 和 y。

### 表 1.4

| 运算符 | 功能 |
|---|---|
| = | 赋值 |
| += | 加法赋值 |
| -= | 减法赋值 |
| /= | 除法赋值 |
| *= | 乘法赋值 |
| %= | 取模赋值 |

- 3. 添加代码以使用赋值运算符（清单 1.12）。
- 4. 保存 assignment.m。
- 5. 运行 assignment 程序。你应该看到以下内容：

```
x = 0.
x = 5 --> x: 5.
x += 5 --> x: 10.
x -= 5 --> x: 5.
x *= 5 --> x: 25.
x /= 5 --> x: 5.
```

```
#include <stdio.h>

int main(void)
{
    float x = 0;
    float y = 5;

    printf("x = %2.0f.\n", x);

    x = y;
    printf("x = %2.0f --> x: %2.0f.\n", y, x);

    x += y;
    printf("x += %2.0f --> x: %2.0f.\n", y, x);

    x -= y;
    printf("x -= %2.0f --> x: %2.0f.\n", y, x);

    x *= y;
    printf("x *= %2.0f --> x: %2.0f.\n", y, x);

    x /= y;
    printf("x /= %2.0f --> x: %2.0f.\n", y, x);

    return 0;
}
```

### 清单 1.11 启动 assignment.m。

### 清单 1.12 使用赋值运算符的 assignment.m 程序。

## 使用递增和递减运算符

Objective-C 还支持另外两个运算符：++ 递增运算符和 -- 递减运算符。例如，要递增名为 temperature 的变量中的值，你可以写 temperature++，这会将 temperature 中的值加 1。要递减该值，请输入 temperature--，这会将 temperature 中的值减 1。

你可以在变量之前或之后使用 ++ 和 --，位置会产生不同的影响。表达式 ++x 先给 x 加 1，然后再计算代码行的其余部分；而表达式 x++ 先计算代码行，然后在当前代码行执行完毕后，再递增 x 中的值。

例如，假设你有以下代码：

```
float x = 0;
float y = 5;

x = y++;
printf (
    "After x = y++:  %2.0f y: %2.0f.\n",
    x, y);
```

这段代码将打印 x: 5 y:6，因为赋值操作后才执行递增操作。另一方面，假设你执行：

```
x = ++y;
printf (
    "After x = ++y:  %2.0f y: %2.0f.\n",
    x, y);
```

这段代码将打印 x: 7 y: 7，因为先完成递增，然后再执行赋值。

让我们测试递增运算符。

- ✔ 提示
- ■ 递减运算符的工作方式与递增运算符相同。

## 使用 Objective-C 递增运算符：

- 1. 创建一个名为 increment.m 的新程序。
- 2. 在 increment.m 中，输入清单 1.13 所示的代码。此代码声明两个变量：x 和 y。
- 3. 添加代码以使用递增运算符（清单 1.14）。
- 4. 保存 increment.m。
- 5. 运行 increment.m 程序。你应该看到以下内容：
- x: 0; y: 5.
- After x = y++ x: 5 y: 6.
- After x = ++y x: 7 y: 7.

### 清单 1.13 启动 increment.m。

```
#include <stdio.h>
int main(void)
{
    float x = 0;
    float y = 5;
    .
    .
    .
    return 0;
}
```

### 清单 1.14 使用递增运算符的 increment.m 程序。

```
#include <stdio.h>
int main(void)
{
    float x = 0;
    float y = 5;
    printf ("x: %2.0f y: %2.0f.\n", x, y);
    x = y++;
    printf ("\nAfter x = y++ x: %2.0f y: %2.0f.\n", x, y);
    x = ++y;
    printf ("\nAfter x = ++y x: %2.0f y: %2.0f.\n", x, y);
    return 0;
}
```

## 使用强制类型转换运算符更改类型

假设你想在名为 cast.m 的程序中查找两个浮点数的模。你可能会输入以下代码：

```
float x = 5;
float y = 3;
int result = 0;
result = x % y;
```

但是，运行此代码时，Objective-C 编译器会返回一条错误消息：

```
cast.m: In function 'main':
cast.m:12: error: invalid operands to binary %
```

问题在于，取模运算符需要整数操作数。要解决此问题，你可以使用 (int) 强制类型转换运算符，暂时将浮点变量转换为整数变量，如下所示：

```
float x = 5;
float y = 3;
int result = 0;
result = (int) x % (int) y;
```

现在一切正常。

你可以使用强制类型转换运算符在各种类型之间进行转换：(int)、(float)、(long) 等等。

## 使用强制类型转换运算符：

- 1. 创建一个名为 cast.m 的新程序。
- 2. 在 cast.m 中，输入清单 1.15 所示的代码。此代码声明三个变量：x、y 和 result。
- 3. 添加代码以使用取模运算符和 (int) 强制类型转换运算符（清单 1.16）。
- 4. 保存 cast.m。
- 5. 运行 cast.m 程序。你应该看到以下内容：x: 5 y: 3. x 对 y 取模的结果是 2

```
#include <stdio.h>
int main(void)
{
    float x = 5;
    float y = 3;
    int result = 0;
    .
    .
    .
    return 0;
}
```

```
#include <stdio.h>
int main(void)
{
    float x = 5;
    float y = 3;
    int result = 0;
    printf ("x: %2.0f y: %2.0f\n", x, y);
    result = (int) x % (int) y;
    printf ("The result of x mod y is %i\n", result);
    return 0;
}
```

