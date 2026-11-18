

告诉任务管理器你正在执行一组不可中断的语句要好得多、简单得多。在 pthreads 中，这是通过互斥锁完成的：

```
pthread_mutex_lock(&buffer_mutex);
++count;
*in_ptr = ch;
++in_ptr;
pthread_mutex_unlock(&buffer_mutex);
```

## 答案 93：成员变量按声明顺序初始化.

在这种情况下，语句：

```
) : width(i_width),
        height(i_height),
        area(width*height)
```

按声明顺序执行：1) area，2) width，3) height。这意味着 area 使用未定义的 width 和 height 值进行初始化，然后才初始化 width 和 height。

## 避免 35：编写构造函数，使变量按声明顺序初始化。（如果不这样做，编译器会替你完成，并引起混淆。）

## 避免 36：永远不要使用成员变量来初始化其他成员变量。

## 答案 94：在 K&R 风格函数中，参数声明紧跟在第一个左花括号之前。

这意味着声明：

```
int sum(i1, i2, i3)
{
```

声明了三个默认（int）类型的参数。之后的任何内容都声明为局部变量。

特别是

```
int sum(i1, i2, i3)
{
    int i1;   /* Local variable, not parameter */
    int i2;   /* Local variable, not parameter */
    int i3;   /* Local variable, not parameter */
```

结果是程序没有对三个参数求和，而是将三个未初始化的局部变量相加。难怪我们会得到奇怪的结果。

## 答案 95：问题出在语句：

```
24 sscanf(line, "%c %d", oper, value);
```

sscanf 函数以指针作为其参数。（请记住 C 不会检查参数的正确类型。）在这种情况下，我们给 sscanf 传递了一个字符和一个整数。我们应该传递一个字符指针和一个整数指针：

```
24 sscanf(line, "%c %d", &oper, &value);
```

## 答案 96：程序使用原始 I/O 来完成其工作（使用 read 和 write 系统调用）。该程序对每个字符执行一次原始读取和一次原始写入。操作系统调用代价高昂，该程序每复制一个字节就使用 2 次（一次读取和一次写入）。

为了加快程序速度，减少操作系统调用。可以通过两种方式实现：

- 通过将输入和输出 fstream 而不是文件描述符来使用缓冲 I/O 系统。
- 一次读取和写入多个字符。

## 答案 97：问题出在语句：

```
for (index = 0; string[index] != '\0'; ++index)
/* do nothing */
return (index);
```

/* do nothing */ 语句后面没有分号。

return 是 for 语句的一部分。正确缩进后，代码应该是这样的：

```
for (index = 0; string[index] != '\0'; ++index)
    /* do nothing */
    return (index);
```

从这段代码可以看出，第一次循环时，for 循环索引为零并且执行 return。这就是为什么所有字符串长度都为零。

程序员想要的是：

```
for (index = 0; string[index] != '\0'; ++index)
    /* do nothing */;
return (index);
```

## 答案 98：问题在于类不是通过 C++ new 运算符分配的，而是使用了旧式 C malloc 运算符。这在不调用构造函数的情况下为类创建空间。

更糟糕的是，还调用 memset 将类清零。

```
result = (struct info *)malloc(sizeof(struct info));
memset(result, '\0', sizeof(result));
```

程序员应该写的是：

```
result = new info;
```

## 注意

作者最初在试图调试的一个大型库中发现了这个问题。由于库的大小和混乱的复杂性，他花了一周时间才找到 malloc 的位置。

## 答案 99：语句：

```
out_file << ch;
```

不会将字符发送到输出。不管它的名字是什么，ch 变量的类型是整数。结果是整数被打印到输出。这就是为什么输出文件充满了整数。

这是 C++ 的输出参数自动类型检测妨碍你的唯一情况。旧式 C 打印语句会正确处理，例如：

```
printf("%c", ch);
```

但使用 C++ 时，在这种情况下必须进行强制转换才能获得正确结果：

```
out_file << static_cast<char>(ch);
```

## 答案 100：程序输出：

```
First: second Second: second
```

问题在于 readdir 返回指向静态数据的指针。这些数据由 readdir 拥有，并被后续调用覆盖。

情况是这样的：我们调用 scan_dir 并将 first_ptr 设置为指向字符串 first。这正是我们想要的，但包含名称的数组是静态的，当我们再次调用 readdir 时，它使用同一个缓冲区来存储名称 second。因此现在 first_ptr 指向 second，这就是我们遇到麻烦的原因。

![](img/fd57250d9710af5904d77c59c6a6ff84_436_0.png)

## 答案 101：在基类析构函数中，我们调用函数 clear。

此函数调用纯虚函数 delete_data。

在销毁过程中，派生类首先被删除。当派生类消失时，delete_data 的定义也随之消失。接下来，调用基类析构函数。在这种情况下，我们的 list 类间接调用 delete_data，它是纯虚函数。因为没有派生类，运行时系统导致程序中止。

## 避免 37：不要从抽象类的构造函数或析构函数中调用纯虚函数。

## 答案 102：我期望的结果是：

```
First 1
First 1
First 1
Second 1
Second 2
Second 3
```

但实际结果是：

```
First 0
First 0
First 0
Second 0
Second 1
Second 2
```

问题出在语句：

```
return (i++);
```

我知道这会给 i 加 1 然后返回。问题是 i++ 是递增前的 i 的值。所以该语句实际上做的是：

- 保存 i 的值。
- 递增 i。
- 返回保存的值。

所以这些行：

```
i = 1;
return (i++);
```

会返回 1，而不是人们可能期望的 2。

## 避免 38：将 ++ 和 -- 单独放在行上。

## 答案 103：问题在于在某些系统上，long 必须按四字节边界对齐。让我们来看看我们的结构：

```
struct end_block_struct
{
    unsigned long int next_512_pos;    // (0123)
    unsigned char next_8k_pos1;        // (4)
    unsigned char next_8k_pos2;        // (5)

    unsigned long int prev_251_pos;    // (6789)
}
```

6 不能被 4 整除，因此编译器添加两个填充字节使其跳到 8。所以我们实际上拥有的是：

```
struct end_block_struct
{
    unsigned long int next_512_pos;    // (0123)
    unsigned char next_8k_pos1;        // (4)
    unsigned char next_8k_pos2;        // (5)
    unsigned char pad1, pad2;          // (67)
    unsigned long int prev_251_pos;    // (89 10 11)
}
```

这不是预期的结果。

## 避免 39：在代码中放置类似这样的语句

```
assert(sizeof(end_block_struct) == 16);
```

在你的代码中，以捕获引起此问题的编译器。

另一种避免方法是将结构的每个成员设为字节，并自己组装 short 和 long int。然而，这工作量更大。

## 答案 104：邮政编码 44101 对于 MS-DOS 的 16 位整数来说太大了。16 位整数能容纳的最大数字是 32,767。结果是数字溢出到符号位，导致出错。

## 注意

Win32 系统使用 32 位整数，因此此问题不会出现在当前版本的 Microsoft Windows 上。

## 答案 105：ABORT 宏被展开为两条语句。因此 if 语句的结果是：

```
if (value < 0)
    std::cerr << "Illegal root" << std::endl;
    exit(8);
```

或者正确缩进后：

```
if (value < 0)
    std::cerr << "Illegal root" << std::endl;
    exit(8);
```

从这个输出很容易看出为什么我们总是退出。

## 避免 40：使用内联函数而不是多语句宏。

```
inline void ABORT(const char msg[]) {
    std::cerr << msg << std::endl;
    exit(8);
}
```

## 避免 41：如果必须使用多语句宏，请用花括号括起来：

```
#define ABORT(msg) \
{std::cerr << msg << std::endl;exit (8);}
```

## 答案 106：问题出在语句：

```
char prev_ch = '\0';
```

因为 prev_ch 是自动变量，该变量在每次循环开始时创建和初始化。这意味着对于第一个 if，变量 prev_ch 总是保持 '\0'，我们永远无法匹配双字母。

## 答案 107：这个程序犯了一个大错误，即使用浮点数表示金钱。浮点数可能不精确。在累加大量浮点数时，一些错误可能会混入。

解决方案是修改程序，将金钱存储为整数个分，而不是分数美元。

## 避免 42：不要对金钱或任何你希望精确表示的东西使用浮点数。

## 答案 108：printf 调用会打印你给它的任何字符串。如果向字符串加 1，你会得到去掉第一个字符的字符串。

所以：

