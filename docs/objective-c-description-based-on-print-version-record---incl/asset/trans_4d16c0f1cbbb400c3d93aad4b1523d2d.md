

## 使用逻辑运算器

在上一个任务中，我们检查温度是否小于 72：

```
#include <stdio.h>

int main(void)
{
    int temperature = 71;

    if (temperature < 72)
    {
        printf("Could be a little warmer.\n");
    }

    return 0;
}
```

如果你想检查温度是否在 70 度到 74 度之间，可以使用逻辑运算器。逻辑运算器允许你连接真或假的子句。表 2.2 列出了逻辑运算器。

### 使用逻辑运算器：

- 1. 创建一个名为 logical.m 的新程序。
- 2. 在 logical.m 中，输入清单 2.9 所示的代码。
- 3. 如果温度在测试范围内，显示一条消息（清单 2.10）。
- 4. 保存 logical.m。
- 5. 运行 logical.m 程序。你应该看到以下内容：Nice weather。

```
#include <stdio.h>

int main(void)
{
    int temperature = 71;

    if (temperature < 74
        && temperature > 70 )
    {
        .
        .
        .
    }

    return 0;
}
```

清单 2.9 logical.m 起始代码。

```
#include <stdio.h>

int main(void)
{
    int temperature = 71;

    if (temperature < 74
        && temperature > 70 )
    {
        printf("Nice weather.\n");
    }

    return 0;
}
```

清单 2.10 logical.m 程序。

| 运算符 | 描述 |
| :--- | :--- |
| ! | 非。反转条件的真/假值。 |
| && | 与。两个子句都必须为真，结果表达式才为真。 |
| || | 或。任一子句为真，结果表达式即为真。 |

表 2.2 Objective-C 逻辑运算器

## 使用条件运算器

我们已经了解如何在代码中使用 if 语句进行决策，并执行其他代码以匹配这些决策的结果。

你也可以使用条件运算器进行决策。此运算器允许你计算表达式并根据结果执行代码。条件运算器的格式如下：

```
conditional ? expression1 : expression2;
```

Objective-C 计算条件，如果为真，则执行 expression1；如果为假，则执行 expression2。此表达式返回的值是被执行的表达式。例如，你可能希望将温度限制在 72，如果大于 72，则将其设置为 72。使用条件运算器的方法如下：

```
#include <stdio.h>

int main(void)
{
    int temperature = 78;
    temperature = temperature > 72 ?
        temperature = 72 : temperature;
    printf("The temperature is %i.\n",
        temperature);
    return 0;
}
```

在这里，如果温度大于 72，则第一个表达式 72 从条件运算器返回。如果小于 72，则返回温度本身。

### 使用 Objective-C 条件运算器：

- 1. 创建一个名为 conditional.m 的新程序。
- 2. 在 conditional.m 中，输入清单 2.11 所示的代码。
   此代码创建温度变量和使用条件运算器的语句，以确保温度被限制。
- 3. 添加显示结果的代码（清单 2.12）。
- 4. 保存 conditional.m。
- 5. 运行 conditional.m 程序。
   你应该看到以下内容：
   温度是 72。

```
#include <stdio.h>
int main(void)
{
    int temperature = 78;
    temperature = temperature > 72 ?
    temperature = 72 : temperature;
    .
    .
    .
}
```

清单 2.11 conditional.m 起始代码。

```
#include <stdio.h>
int main(void)
{
    int temperature = 78;
    temperature = temperature > 72 ?
    temperature = 72 : temperature;
    printf("The temperature is %i.\n", temperature);
    return 0;
}
```

清单 2.12 conditional.m 程序。

## 使用 for 循环

循环让计算机擅长做的事情：快速执行许多操作。循环让你反复执行一段代码，通常在每次循环迭代（即每次循环）中对不同的数据进行操作。

for 循环的格式如下：

```
for(initialization; end_condition;
 after_loop_expression)
{
 body
 }
```

在这里，initialization 是循环开始前计算的表达式；你通常在此处将 loop_index 变量（用于跟踪循环执行次数）设置为零。end_condition 规范是一个表达式（例如 loop_index < 5），当它不再为真时结束循环。after_loop_expression 规范在循环体（for 语句后面的花括号中）执行后执行；你通常在此处递增 loop_index 值。

以下是一个使用 for 循环显示消息“你将看到五次”的示例：

```
int main(void)
{
 int loop_index;

 for (loop_index = 0; loop_index < 5;
 loop_index++)
 {
 printf(
 "You’ll see this five times.\n");
 }

 return 0;
}
```

### 使用 Objective-C for 循环：

- 1. 创建一个名为 for.m 的新程序。
- 2. 在 for.m 中，输入清单 2.13 所示的代码。此代码创建一个执行五次的 for 循环。
- 3. 添加每次循环时显示消息的代码（清单 2.14）。
- 4. 保存 for.m。
- 5. 运行 for.m 程序。

你应该看到以下内容：
“你将看到五次。”
“你将看到五次。”
“你将看到五次。”
“你将看到五次。”
“你将看到五次。”

```
int main(void)
{
    int loop_index;

    for (loop_index = 0; loop_index < 5;
         loop_index++)
    {
        .
        .
        .
    }

    return 0;
}
```

清单 2.13 for.m 起始代码。

```
int main(void)
{
    int loop_index;

    for (loop_index = 0; loop_index < 5;
         loop_index++)
    {
        printf(
            "You'll see this five times.\n");
    }

    return 0;
}
```

清单 2.14 for.m 程序。

## 使用 while 循环

Objective-C 提供另一种流行的循环：while 循环。当某个条件为真时，此循环会继续执行其主体。while 循环的格式如下：

```
while(condition)
{
 body
}
```

while 循环检查条件表达式，如果为真，则执行循环体中的代码。当条件被测试并发现为假时，循环停止执行。

以下是一个显示消息“你将看到五次”的 while 循环示例：

```
#include <stdio.h>

int main(void)
{
 int loop_index = 0;

 while (loop_index < 5)
 {
 printf("You'll see this five times.\n");
 loop_index++;
 }

 return 0;
}
```

### 使用 Objective-C while 循环：

- 1. 创建一个名为 while.m 的新程序。
- 2. 在 while.m 中，输入清单 2.15 所示的代码。
   此代码创建一个执行五次的 while 循环。
- 3. 添加每次循环时显示消息并递增 loop_index 的代码，while 循环在每次循环迭代之前检查 loop_index（清单 2.16）。
- 4. 保存 while.m。
- 5. 运行 while.m 程序。

你应该看到以下内容：
“你将看到五次。”
“你将看到五次。”
“你将看到五次。”
“你将看到五次。”
“你将看到五次。”

```
#include <stdio.h>
int main(void)
{
    int loop_index = 0;
    while (loop_index < 5)
    {
    .
    .
    .
    }
    return 0;
}
```

清单 2.15 while.m 起始代码。

```
#include <stdio.h>
int main(void)
{
    int loop_index = 0;
    while (loop_index < 5)
    {
    printf("You'll see this five times.\n");
    loop_index++;
    }
    return 0;
}
```

清单 2.16 while.m 程序。

## 使用 do...while 循环

Objective-C 提供的另一种流行循环是 do...while 循环。与 while 循环类似，当某个条件为真时，此循环会继续执行其主体，但与 while 循环不同，它在循环主体执行后检查条件。do...while 循环的格式如下：

```
do
{
    body
} while(condition);
```

do...while 循环执行其主体，然后检查条件表达式：如果为真，循环再次执行。当条件被测试并发现为假时，循环停止执行。

除了 while 循环，为什么还需要 do...while 循环？当循环条件首次在循环内部设置时，通常会使用 do...while 循环：例如，如果你正在从文件读取并在文件末尾终止循环，你需要至少尝试从文件读取一次，以查看文件是否包含要读取的数据，然后才终止循环。

以下是一个显示消息“你将看到五次”的示例。这次使用了 do...while 循环：

```
#include <stdio.h>

int main(void)
{
    int loop_index = 0;

    do {
        printf(
        "You'll see this five times.\n");
        loop_index++;
    } while (loop_index < 5);

    return 0;
}
```

