

## 2.1 C 程序的基本结构

C 程序的结构包含以下几个部分：

- 文档部分（文档章节）
- 预处理语句（链接章节）
- 定义章节
- 全局声明
- main() 函数
  - 声明部分
  - 执行部分
- 用户定义函数（子程序章节）

### C 程序的结构

```c
//Calculate the area of a circle
#include<stdio.h>
#define pi 3.14
int radius = 5;
float areaofcircle(int a);
int main()
{
    float Area;
    Area = areaofcircle(radius);
    printf(" The area of a circle with radius %d\ncm is %.2f cmsquare \n", radius, Area);
    return 0;
}
float areaofcircle(int a)
{
    float output;
    output = pi * radius * radius;
    return output;
}
```

文档部分通常包含注释行的集合，用于给出程序名称、作者或程序员姓名等。

- 第二部分是链接部分，它指示编译器连接到系统库中的各种函数。
- 定义部分定义所有符号常量，例如通过使用 #define 指令。
- 全局声明部分用于定义在整个程序中全局使用并在多个函数中使用的变量。此部分还声明所有用户定义的函数。

- 所有 C 程序都必须包含 main()，它包含两个部分：
  - 声明部分：声明部分是声明所有变量的部分。
  - 执行部分：执行部分以左花括号开始，以右花括号结束。声明部分和执行部分都在花括号内。

- 子程序部分处理从 main() 调用的所有用户定义函数。这些用户定义函数在 main() 函数之后声明并通常定义。

让我们看看一段简单的代码，它将打印单词 "Hello World" –

```c
/* My first program in C */
#include <stdio.h>
int main() {
printf("Hello World! \n");
return 0;
}
```

输出
Hello World!

如果我们查看上述程序的各个部分 –

- 第一个 /*...*/ 会被编译器忽略，它被放置用于在程序中添加额外注释。因此，这样的行称为程序中的注释。
- 程序的下一行 #include <stdio.h> 是预处理命令，它告诉 C 编译器在进行实际编译之前包含 stdio.h 文件。
- 下一行 int main() 是主函数，程序执行从此处开始。

> 下一行 printf(...) 是 C 中可用的另一个函数，它会在屏幕上显示消息 "Hello, World!"。

> 下一行 return 0; 终止 main() 函数并返回值 0。

### 2.1.1 C 中的字符集

#### 什么是字符集？

字符集定义了可以在源程序中使用或在程序运行时解释的有效字符。

就像每种语言都包含用于构建单词、语句等的一组字符一样，C 语言也有一组 256 个字符。

每个 C 程序都包含语句。这些语句使用单词构建，而这些单词使用 C 字符集中的字符构建。

C 字符集分为四类，

- 字母
  - 大写字符 (A-Z)
  - 小写字符 (a-z)
- 数字
  - 0 到 9 的所有数字
- 空白字符
  - 空格
  - 换行
  - 回车
  - 水平制表符
- 特殊字符
  - 'C' 中的特殊字符如下表所示，

| 序号 | 字符 | 含义 | 序号 | 字符 | 含义 |
|-----|-----------|---------|-----|-----------|---------|
| 1 | , | 逗号 | 16 | { | 左花括号 |
| 2 | . | 句号 | 17 | } | 右花括号 |
| 3 | ; | 分号 | 18 | [ | 左方括号 |
| 4 | : | 冒号 | 19 | ] | 右方括号 |
| 5 | ? | 问号 | 20 | ( | 左圆括号 |
| 6 | ' | 撇号 | 21 | ) | 右圆括号 |
| 7 | " | 双引号 | 22 | & | 和符号 |
| 8 | ! | 感叹号 | 23 | ^ | 脱字符 |
| 9 | \| | 垂直线 | 24 | + | 加法 |
| 10 | / | 正斜杠 | 25 | - | 减法 |
| 11 | \ | 反斜杠 | 26 | * | 乘法 |
| 12 | ~ | 波浪号 | 27 | / | 除法 |
| 13 | _ | 下划线 | 28 | > | 大于号或右尖括号 |
| 14 | $ | 美元符号 | 29 | < | 小于号或左尖括号 |
| 15 | % | 百分号 | 30 | # | 井号 |

在 C 编程中，字符变量保存 ASCII（美国信息交换标准代码）值（0 到 127 之间的整数），而不是字符本身。这个整数值是字符的 ASCII 代码。当键盘上按下一个键时，计算机将键入字符的 ASCII 表示存储到主内存中。

下表显示了各种字符的 ASCII 值范围：

- 字符 A – Z：ASCII 值 65 – 90
- 字符 a – z：ASCII 值 97 – 122
- 字符 0 – 9：ASCII 值 48 – 57
- 特殊符号：ASCII 值 0 – 47, 58 – 64, 91 – 96, 123 – 127

| 十进制 | 字符 | 描述 | 注意 |
|-------|-----------|-------------|------|
| 32 | | 空格 | 'Space' 的 ASCII 值为 32 |
| 33 | ! | 感叹号 | 'Exclamation mark' 的 ASCII 值为 33 |
| 34 | " | 双引号（或语音标记） | 'Double quotes (or speech marks)' 的 ASCII 值为 34 |
| 35 | # | 数字 | 'Number' 的 ASCII 值为 35 |
| 36 | $ | 美元符 | 'Dollar' 的 ASCII 值为 36 |
| 37 | % | 百分号 | 'Per cent sign' 的 ASCII 值为 37 |
| 38 | & | 和符号 | 'Ampersand' 的 ASCII 值为 38 |
| 39 | ' | 单引号 | 'Single quote' 的 ASCII 值为 39 |
| 40 | ( | 左圆括号（或左方括号） | 'Open parenthesis (or open bracket)' 的 ASCII 值为 40 |
| 41 | ) | 右圆括号（或右方括号） | 'Close parenthesis (or close bracket)' 的 ASCII 值为 41 |
| 42 | * | 星号 | 'Asterisk' 的 ASCII 值为 42 |
| 43 | + | 加号 | 'Plus' 的 ASCII 值为 43 |
| 44 | , | 逗号 | 'Comma' 的 ASCII 值为 44 |
| 45 | - | 连字符 | 'Hyphen' 的 ASCII 值为 45 |
| 46 | . | 句点、点或句号 | 'Period, dot or full stop' 的 ASCII 值为 46 |
| 47 | / | 斜杠或除号 | 'Slash or divide' 的 ASCII 值为 47 |
| 48 | 0 | 零 | 'Zero' 的 ASCII 值为 48 |
| 49 | 1 | 一 | 'One' 的 ASCII 值为 49 |
| 50 | 2 | 二 | 'Two' 的 ASCII 值为 50 |
| 51 | 3 | 三 | 'Three' 的 ASCII 值为 51 |
| 52 | 4 | 四 | 'Four' 的 ASCII 值为 52 |
| 53 | 5 | 五 | 'Five' 的 ASCII 值为 53 |
| 54 | 6 | 六 | 'Six' 的 ASCII 值为 54 |
| 55 | 7 | 七 | 'Seven' 的 ASCII 值为 55 |
| 56 | 8 | 八 | 'Eight' 的 ASCII 值为 56 |
| 57 | 9 | 九 | 'Nine' 的 ASCII 值为 57 |
| 58 | : | 冒号 | 'Colon' 的 ASCII 值为 58 |
| 59 | ; | 分号 | 'Semicolon' 的 ASCII 值为 59 |
| 60 | < | 小于号（或左尖括号） | 'Less than (or open angled bracket)' 的 ASCII 值为 60 |
| 61 | = | 等号 | 'Equals' 的 ASCII 值为 61 |
| 62 | > | 大于号（或右尖括号） | 'Greater than (or close angled bracket)' 的 ASCII 值为 62 |
| 63 | ? | 问号 | 'Question mark' 的 ASCII 值为 63 |
| 64 | @ | At 符号 | 'At symbol' 的 ASCII 值为 64 |
| 65 | A | 大写 A | 'Uppercase A' 的 ASCII 值为 65 |
| 66 | B | 大写 B | 'Uppercase B' 的 ASCII 值为 66 |
| 67 | C | 大写 C | 'Uppercase C' 的 ASCII 值为 67 |
| 68 | D | 大写 D | 'Uppercase D' 的 ASCII 值为 68 |
| 69 | E | 大写 E | 'Uppercase E' 的 ASCII 值为 69 |
| 70 | F | 大写 F | 'Uppercase F' 的 ASCII 值为 70 |
| 71 | G | 大写 G | 'Uppercase G' 的 ASCII 值为 71 |
| 72 | H | 大写 H | 'Uppercase H' 的 ASCII 值为 72 |
| 73 | I | 大写 I | 'Uppercase I' 的 ASCII 值为 73 |
| 74 | J | 大写 J | 'Uppercase J' 的 ASCII 值为 74 |

