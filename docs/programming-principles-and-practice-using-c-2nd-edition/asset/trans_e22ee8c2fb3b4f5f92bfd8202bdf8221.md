

目前为止一切都清楚吗？即使清楚，我们也希望已经让你相信，在无符号整数中玩弄那额外的一位精度就是在玩火。这可能会令人困惑，因此是潜在的错误来源。

如果整数溢出会发生什么？请看：

```
Int i = 0;
while (++i) print(i); // print i as an integer followed by a space
```

将打印出什么值序列？显然，这取决于Int的定义（不，这一次，使用大写I不是拼写错误）。对于位数有限的整数类型，我们最终会溢出。如果Int是无符号的（例如，unsigned char、unsigned int 或 unsigned long long），++是模运算，因此在可表示的最大数之后我们得到0（循环随之终止）。如果Int是有符号整数（例如，signed char），数字会突然变为负数，并开始向0回升（循环将在0处终止）。例如，对于signed char，我们将看到 1 2 ... 126 127 -128 -127 ... -2 -1。

如果整数溢出会发生什么？答案是，我们仿佛有足够的位数一样继续，但丢弃结果中不适合存储结果的整数的任何部分。该策略会丢失最左边（最高位）的位。当我们赋值时，我们会看到同样的效果：

```
int si = 257; // doesn't fit into a char
char c = si; // implicit conversion to char
unsigned char uc = si;
signed char sc = si;
print(si); print(c); print(uc); print(sc); cout << '\n';
```

```
si = 129; // doesn't fit into a signed char
c = si;
uc = si;
sc = si;
print(si); print(c); print(uc); print(sc);
```

我们得到

| | | | |
|---|---|---|---|
| 257 | 1 | 1 | 1 |
| 129 | -127 | 129 | -127 |

这个结果的解释是，257比8位所能容纳的多2（255是“8个1”），而129比7位所能容纳的多2（127是“7个1”），因此符号位被置位。旁注：这个程序显示我们机器上的char是有符号的（c的行为与sc相同，与uc不同）。

## 试一试

在一张纸上画出位模式。使用纸张，然后算出si=128时的答案是什么。然后运行程序，看看你的机器是否同意。

旁注：我们为什么引入那个print()函数？我们可以尝试

```
cout << i << '';
```

但是，如果i是char，我们就会将其作为字符而非整数值输出。因此，为了统一处理所有整数类型，我们定义了

```
template<typename T> void print(T i) { cout << i << '\n'; }
```

```
void print(char i) { cout << int(i) << '\n'; }
```

```
void print(signed char i) { cout << int(i) << '\n'; }
```

```
void print(unsigned char i) { cout << int(i) << '\n'; }
```

总结：你可以像使用有符号整数一样使用无符号整数（包括普通算术），但尽可能避免这样做，因为这很棘手且容易出错。

- 尽量永远不要仅为了多获得一位精度而使用无符号整数。
- 如果你需要一位额外的位，你很快就会需要另一位。

不幸的是，你无法完全避免无符号算术：

- 标准库容器的下标使用无符号整数。
- 有些人喜欢无符号算术。

## 25.5.4 位操作

我们为什么要操作位呢？嗯，我们大多数人宁愿不这么做。“位操作”是低级的且容易出错的，所以当我们有替代方案时，我们会采用它们。然而，位既是基础的又非常有用，所以我们中的许多人不能假装它们不存在。这听起来可能有点消极和令人沮丧，但这是故意的。有些人真的很喜欢玩弄位和字节，因此值得记住，位操作是你在不得不做时才做的事情（在这个过程中可能会玩得很开心），但位不应该无处不在出现在你的代码中。

引用John Bentley的话：“玩弄位的人会被位咬伤”以及“玩弄字节的人会被字节咬伤。”

那么，我们何时操作位呢？有时我们应用程序的自然对象本身就是位，因此我们应用领域中的一些自然操作就是位操作。这样的领域示例包括硬件指示符（“标志”）、低级通信（我们需要从字节流中提取各种类型的值）、图形（我们需要从多个图像层合成图片）以及加密（参见下一节）。

例如，考虑如何从整数中提取（低级）信息（也许是因为我们想像二进制I/O那样将其作为字节传输）：

```
void f(short val) // assume 16-bit, 2-byte short integer
{
    unsigned char right = val&0xff; // rightmost (least significant) byte
    unsigned char left = val>>8; // leftmost (most significant) byte
    // ...
    bool negative = val&0x8000; // sign bit
    // ...
}
```

这样的操作很常见。它们被称为“移位与掩码”。我们“移位”（使用<<或>>）将要考虑的位放置到字的最右边（最低位）部分，以便轻松操作。我们“掩码”使用（&）连同一个位模式（这里是0xff）来消除（置零）结果中不想要的位。

当我们想要为位命名时，我们通常使用枚举。例如：

```
enum Printer_flags {
    acknowledge=1,
    paper_empty=1<<1,
    busy=1<<2,
    out_of_black=1<<3,
    out_of_color=1<<4,
};
```

这定义了每个枚举器都具有其名称所指示的确切值：

| 名称 | 值 | 十六进制 | 二进制 |
| :--- | :--- | :--- | :--- |
| out_of_color | 16 | 0x10 | 0001 0000 |
| out_of_black | 8 | 0x8 | 0000 1000 |
| busy | 4 | 0x4 | 0000 0100 |
| paper_empty | 2 | 0x2 | 0000 0010 |
| acknowledge | 1 | 0x1 | 0000 0001 |

这样的值很有用，因为它们可以独立组合：

```
unsigned char x = out_of_color | out_of_black; // x becomes 24 (11000)
x |= paper_empty; // x becomes 26 (24+2)
```

注意|=可以读作“设置一位”（或“设置一些位”）。同样，&可以读作“是否设置了一位？”例如：

```
if (x & out_of_color) { // Is out_of_color set? (yes, it is)
...
}
```

我们仍然可以使用&来掩码：

```
unsigned char y = x & (out_of_color | out_of_black); // y becomes 24
```

现在y拥有来自x的第4位和第3位（out_of_color和out_of_black）的副本。

将枚举用作一组位非常常见。这样做时，我们需要一个转换来将位逻辑运算的结果“转换回”枚举。例如：

```
Flags z = Printer_flags(out_of_color | out_of_black); // if (z == out_of_color) ...
```

需要强制转换的原因是编译器无法知道out_of_color | out_of_black的结果是Flags变量的有效值。编译器的怀疑是有道理的：毕竟，没有枚举器的值为24（out_of_color | out_of_black），但在这种情况下，我们知道该赋值是合理的（编译器不知道）。

## 25.5.5 位字段

如前所述，硬件接口是位经常出现的一个领域。通常，接口被定义为各种大小的位和数字的混合体。这些“位和数字”通常被命名，并出现在字的特定位置，通常称为 _设备寄存器_。C++有一种特定的语言设施来处理这种固定布局：_位字段_。考虑操作系统深处的页面管理器中使用的页号。以下是操作系统手册中的一个图表：

| 位置 | 31: | 9: | 6: | 3: | 2: | 1: | 0: |
|---|---|---|---|---|---|---|---|
| PPN | 22 | 3 | 3 | 1 | 1 | 1 | 1 |
| 名称 | PFN | 未使用 | CCA | 脏 | 全局 | 不可达 | 有效 |

32位字被用作两个数值字段（一个22位，一个3位）和四个标志（每个1位）。这些数据的大小和位置是固定的。中间甚至有一个未使用（且未命名）的“字段”。我们可以将其表示为一个结构体：

```c
struct PPN {
    unsigned int PFN : 22 ; // R6000 Physical Page Number
    int : 3 ; // Page Frame Number
    unsigned int CCA : 3 ; // unused
    bool nonreachable : 1 ; // Cache Coherency Algorithm
    bool dirty : 1 ;
    bool valid : 1 ;
    bool global : 1 ;
};
```

我们不得不阅读手册才知道PFN和CCA应被解释为无符号整数，但除此之外，我们可以直接从图表中写出该结构体。位字段从左到右填充一个字。你在冒号后给出一个整数值作为位数。你不能指定绝对位置（例如，第8位）。如果你用位字段“消耗”的位数超过了一个字所能容纳的，不适合的字段会被放入下一个字。希望，这正是你想要的。一旦定义，位字段的使用方式与其他变量完全相同：

```c
void part_of_VM_system(PPN * p)
{
    ...
    if (p->dirty) // contents changed
        // copy to disk
        p->dirty = 0 ;
    }
    ...
}
```

位字段主要省去了你为了获取放置在字中间的信息而进行移位和掩码的麻烦。例如，给定一个名为pn的PPN，我们可以这样提取CCA：

```c
unsigned int x = pn.CCA ; // extract CCA
```

如果我们使用一个名为pni的int来表示相同的位，我们本可以改为编写

```c
unsigned int y = (pni>>4)&0x7 ; // extract CCA
```

