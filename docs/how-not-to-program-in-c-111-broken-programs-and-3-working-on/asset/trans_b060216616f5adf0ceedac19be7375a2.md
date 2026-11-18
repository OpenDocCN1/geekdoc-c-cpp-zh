

## 回答 78：变量的类型如下：

- sam 是一个字符指针（char *）。
- joe 是一个字符（char）。

预处理器处理后，声明变为：

```
char * sam, joe;
```

## 避免 28：使用 typedef 定义新类型，而非 #define。

## 回答 79：C++ 没有 ** 运算符。（至少对于整数而言。）因此 (12 ** 2) 是一个无效的结构。

问题在于，这种错误语法隐藏在一个预处理器宏中，直到第 16 行才会被展开。这就是为什么第 16 行是出现语法错误的那一行。

## 避免 29：尽可能使用 const 而非预处理器宏。该语句：

```
const int GROSS = (12 ** 2);
```

仍然会生成错误消息，但至少行号是正确的。

## 回答 80：问题在于比较的结果是整数 1 或 0。因此表达式：

```
if (a > b > c)
```

变为

```
if ((a > b) > c)
```

因为 a 大于 b，a > b 的结果是 1，因此我们现在有

```
if (1 > c)
```

这为假，因此执行 else 子句。

## 回答 81：程序员怀疑在读取数据项 #500 时发生了奇怪的事情。他想在读取该项之前设置一个断点。

问题是，如果他在 get_data 的开头设置断点，他必须执行 500 次调试器 continue 命令才能到达他想要的位置。

所以他在以下行设置断点：

```
seq = seq;
```

注意：更高级的调试器允许用户设置跳过计数，以跳过前 x 次断点停止。我们友好的程序员没有这样好的工具。

## 回答 82：程序员用分号结束 #define 声明。由于预处理器对事物相当照本宣科，分号成为文本的一部分。结果是 USABLE 被定义为：

```
8.5; -1.0;;
```

text_width 的初始化现在变为

```
double text_width = 8.5; -1.0;;
```

或者，正确缩进后，

```
double text_width = 8.5;
-1.0;
;
```

由此我们可以看出问题所在。

## 避免 30：尽可能使用 const 而非 #define。

## 回答 83：问题是缓冲区是一个局部变量。这意味着它在函数调用结束时会消失。不幸的是，printf 不知道这一点，因此之后它仍会将数据写入其中。

下面这行

```
printf("That's all\n");
```

仍会尝试使用该局部变量。

要修复此问题，请将缓冲区声明为 static：

```
static char buffer[BUFSIZ];
```

## 回答 84：问题是优化器。优化器知道变量 debugging 为零。它始终为零。

既然知道了这一点，让我们来看看这个语句：

```
if (debugging)
```

这始终为假，因为 debugging 始终为零。因此此块永远不会执行。这意味着我们可以优化代码：

```
13 if (debugging)
14 {
15   dump_variables();
16 }
```

为以下语句：

```
// Nothing
```

现在让我们看看 debugging 被使用的次数。它在第 11 行初始化，在第 13 行使用。第 13 行被优化掉了，因此 debugging 从未被使用。如果一个变量从未被使用，它可以被优化掉。

结果是一个看起来如下的优化程序：

```
9 void do_work()
10 {
11   // Declaration optimized out
12 }
13
14 // Block optimized out
15 //
16 // End of block that was removed
17 // Do real work
18 }
```

现在我们的程序员想使用 debugging 变量来帮助他调试。问题是优化后没有 debugging 变量。

问题是 C++ 不知道程序员打算使用魔法（调试器）在它背后更改变量。如果你打算做这样的事情，必须告诉编译器。这可以通过将 debugging 变量声明为 volatile 来完成。

```
static volatile int debugging = 0;
```

"volatile" 关键字告诉 C++：“诸如中断例程、调试器命令或其他东西可能会在它背后更改此变量。你不能对其值做任何假设。”

## 回答 85：printf 语句：

```
11 printf("The answer is %d\n");
```

告诉 C 打印一个整数，但未提供一个。printf 函数不知道这一点，因此它会从栈中取下一个数字（某个随机数）并打印它。

程序员应该写的是：

```
printf("The answer is %d\n", answer);
```

## 回答 86：问题是使用 matrix[1,2]。C++ 中的逗号运算符仅返回第二部分的结果。因此表达式 "1,2" 告诉 C++ 丢弃第一部分（1），值为 2。所以 matrix[1,2] 实际上是 matrix[2]。这是指向整数数组的指针，C++ 会将其视为指针进行打印。这就是为什么会打印出奇怪值的原因。

程序员真正想要的是：

```
matrix[1][2]
```

## 回答 87：++ 的前缀版本返回递增后的数字。

因此

```
++++i;
```

告诉 C++ 递增 i，返回结果，然后再次递增变量 i。

++ 的后缀版本（i++）返回变量的副本，然后递增它。

所以

```
++++i
```

- 1. 告诉 C++ 制作 i 的副本（称为 tmp_1）
- 2. 递增 i
- 3. 在 tmp_1 上完成其余工作
- 4. 制作 tmp_1 的副本（称为 tmp_2）
- 5. 递增 tmp_2
- 6. 将 tmp_1 作为表达式的值返回

注意：C++ 不允许你在整数上使用 ++++。只有通过添加一些类的花哨把戏才能做到这一点。

## 避免 31：单独使用 ++ 和 --。

## 回答 88：问题是宏：

```
#define SQR(x) ((x) * (x))
```

当以以下方式调用时

```
SQR(++number)
```

这将展开为

```
((++number) * (++number))
```

这会递增 number 两次，而不是程序员意图的一次。更糟糕的是，编译器可以对各种操作的顺序做出一些决定；因此，此表达式的结果取决于编译器。

## 避免 32：使用内联函数而非参数化宏。

## 避免 33：将 ++ 和 - 单独放在行上。

## 回答 89：优化器知道，虽然子程序计算了 result 的值，但并未使用它。因此，无论是否计算 result，程序的运行结果都相同。于是，优化器查看循环：

```
20   for (i = 0; i < 1863; ++i)
21   {
22       result = factor1 * factor2;
23   }
```

被优化为：

```
20   for (i = 0; i < 1863; ++i)
21   {
22       /* Do nothing */;
23   }
```

当然，我们不需要什么都不做 1,863 次，因此这被优化为：

```
20   /* No loop needed */
21   {
22       /* Do nothing */;
23   }
```

这已经是能优化的极限了。防止优化器对我们这样做的方法是将变量 result 声明为 volatile。程序 110 展示了添加此修复后会发生什么。

## 回答 90：C++ 使用基于零的索引。因此对于数组 [5]，有效元素为：

```
array[0], array[1], array[2], array[3], array[4]
```

然而，程序员使用的是元素 1-5。不存在数组 [5]，因此程序会修改随机内存，导致内存损坏。

这就是为什么大多数 C++ 程序不使用诸如以下的语句：

```
for (i = 1; i <= 5; ++i) {
```

相反，它们使用以下方式计数：

```
for (i = 0; i < 5; ++i) {
```

## 回答 91：问题是，使用以下语句时：

```
result=result/*divisor; /* Do divide */;
```

第一个 /*（语句中间的那个）会启动注释；它不执行除法。因此该语句为：

```
result = result /* a very big comment */;
```

## 避免 34：在运算符周围加空格。这不仅可以避免问题，还能使程序更易读。

```
result=result /*divisor; /* Do divide */;
```

## 回答 92：问题是线程切换可能随时发生。

当 count > 0 时，写入者会从缓冲区移除一个字符。读取者执行两个步骤：

```
++count; // We've got a new character
*in_ptr = ch;// Store the character
```

但在这两个步骤之间可能发生线程切换。

因此，可能发生以下情况：

```
reader:++count; // We've got a new character
thread switch to writer
writer: check count > 0 -- it is
writer: Get the character
thread switch to reader
reader: Put the character in the buffer AFTER writer has already read it.
```

一个解决方案是更改步骤的顺序

```
++count; // We've got a new character
*in_ptr = ch;// Store the character
```

为

```
*in_ptr = ch;// Store the character
++count; // We've got a new character
```

依赖指令顺序来保护共享数据既困难又棘手。

