

要定义位字段赋值，你可以定义一个名为 packedStruct 的结构体，例如如下所示：

```
struct packedStruct
{
    unsigned int f1:1;
    unsigned int f2:1;
    unsigned int f3:1;
    unsigned int type:4;
    unsigned int myIndex:9;
};
```

结构体 packedStruct 被定义为包含五个成员。第一个成员名为 f1，是一个 unsigned int。紧跟在成员名称后面的 1 指定该成员将存储在 1 位中。标志 f2 和 f3 同样被定义为单个位长度。成员 type 被定义为占用 4 位，而成员 index 被定义为 9 位长。

编译器会自动将前面的位字段定义打包在一起。这种方法的好处在于，定义为 packedStruct 类型的变量的字段现在可以以与普通结构体成员相同的便捷方式引用。因此，如果你按如下方式声明了一个名为 packedData 的变量

```
struct packedStruct packedData;
```

你可以使用这个简单的语句轻松将 packedData 的 type 字段设置为 7：

```
packedData.type = 7;
```

你也可以使用类似的语句将此字段设置为 n 的值：

```
packedData.type = n;
```

在这种情况下，你无需担心 n 的值是否太大而无法放入 type 字段；只有 n 的低 4 位会被赋值给 packedData.type。

```
n = packedData.type;
```

从位字段提取值也会自动处理，因此该语句从 packedData 提取 type 字段（根据需要自动将其移至低位），并将其赋值给 n。

你可以在普通表达式中使用位字段，并自动将其转换为整数。因此，该语句

```
i = packedData.index + 5 + 1;
```

是完全有效的，以下语句也是：

```
if ( packedData.f2 )
...
```

这用于测试标志 f2 是开启还是关闭。关于位字段值得注意的一点是，没有保证说明字段在内部是从左到右还是从右到左分配的。因此，如果位字段从右到左分配，f1 将位于低位位置，f2 位于 f1 紧邻左侧的位位置，依此类推。除非你处理的是由不同程序或不同机器创建的数据，否则这不应成为问题。

你也可以在包含位字段的结构体中包含普通数据类型。因此，如果你想定义一个包含一个 int、一个 char 和两个 1 位标志的结构体，以下定义是有效的：

```
struct table_entry
{
    int     count;
    char    c;
    unsigned int f1:1;
    unsigned int f2:1;
};
```

位字段按其在结构体定义中出现的顺序打包到单元中，其中单元的大小由实现定义，且很可能是一个字。Objective-C 编译器不会重新排列位字段定义以尝试优化存储空间。

可以指定一个没有名称的位字段，以跳过字内的某些位。

以下定义定义了一个名为 x_entry 的结构体，它包含一个名为 type 的 4 位字段和一个名为 count 的 9 位字段：

```
struct x_entry
{
    unsigned int type:4;
    unsigned int :3;
    unsigned int count:9;
};
```

未命名字段指定 type 与 count 字段之间隔开 3 位。

关于字段说明的最后一点涉及长度为 0 的未命名字段的特殊情况。你可以使用此方法强制结构体中下一个字段在单元边界的起始处对齐。

## 不要忘记面向对象编程！

现在你知道如何定义一个结构体来存储日期，并且已经编写了各种例程来操作该日期结构体。但是面向对象编程呢？你难道不应该创建一个名为 Date 的类，然后开发用于处理日期对象的方法吗？那难道不是更好的方法吗？好吧，是的，希望在我们讨论在程序中存储日期时，这个想法已经进入了你的脑海。

当然，如果你在程序中需要处理大量日期，定义类和方法来处理日期是一种更好的方法。事实上，Foundation 框架有几个类，名为 NSDate 和 NSCalendarDate，专为此目的而定义。我们将实现一个 Date 类来作为对象而非结构体处理日期，留作你的练习。

## 指针

指针使你能够有效地表示复杂的数据结构，更改作为参数传递给函数和方法的值，并更简洁高效地处理数组。在本章末尾，我们还会让你了解它们对 Objective-C 语言中对象实现的重要性。

我们在第 8 章，“继承”中介绍了指针的概念，当时我们讨论了 Point 和 rectangle 类，并指出你可以对同一个对象有多个引用。

要理解指针的工作方式，你首先必须理解间接的概念。我们在日常生活中就能见到这个概念。例如，假设我需要为打印机购买一个新的墨粉盒。在我工作的公司，采购部门负责所有采购。因此，我会给采购部门的 Jim 打电话，请他为我订购新的墨粉盒。Jim 随后会给当地的供应商店打电话订购墨粉盒。为了获得我的新墨粉盒，我会采取间接方式，因为我不会直接从供应商店订购墨粉盒。

同样的间接概念也适用于 Objective-C 中指针的工作方式。指针提供了一种间接访问特定数据项值的方法。同样，就像有理由通过采购部门订购新墨粉盒（例如，我不需要知道墨粉盒是从哪家特定商店订购的），在 Objective-C 中有时使用指针也是有充分理由的。

话不多说；是时候看看指针实际如何工作了。假设你已按如下方式定义了一个名为 count 的变量：

```
int count = 10;
```

你可以定义另一个名为 intPtr 的变量，使用以下声明来间接访问 count 的值：

```
int *intPtr;
```

星号向 Objective-C 系统定义，变量 intPtr 是指向 int 类型的指针。这意味着程序将使用 intPtr 间接访问一个或多个整数变量的值。

你已经看到我们在以前程序的 scanf 调用中如何使用 & 运算符。这个一元运算符，称为地址运算符，在 Objective-C 中创建指向变量的指针。因此，如果 x 是特定类型的变量，表达式 &x 就是指向该变量的指针。如果你愿意，可以将表达式 &x 赋值给任何已声明为与 x 相同类型的指针的指针变量。

因此，在给定 count 和 intPtr 的定义下，你可以编写如下语句

```
intPtr = &count;
```

以在 intPtr 和 count 之间建立间接引用。地址运算符将变量 count 的指针（而不是 count 的值）赋给变量 intPtr。

图 13.1 说明了 intPtr 和 count 之间建立的链接。有向线说明了 intPtr 不直接包含 count 的值，而是包含指向变量 count 的指针这一概念。

![](img/5fde706c2403471710635b881cbb8ab4_293_0.png)

### 图 13.1 指向整数的指针

要通过指针变量 intPtr 引用 count 的内容，你使用间接运算符，即星号 (*)。如果 x 被定义为 int 类型，语句

```
x = *intPtr;
```

将通过 intPtr 间接引用的值赋给变量 x。由于 intPtr 之前已被设置为指向 count，该语句的效果是将变量 count 中包含的值（即 10）赋给变量 x。程序 13.11 包含了前面的语句，并说明了两个基本的指针运算符：地址运算符 (&) 和间接运算符 (*)。

### 程序 13.11

```
// Program to illustrate pointers

#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int count = 10, x;
    int *intPtr;

    intPtr = &count;
    x = *intPtr;

    NSLog (@"count = %i, x = %i", count, x);

    [pool drain];
    return 0;
}
```

### 程序 13.11 输出

```
count = 10, x = 10
```

变量 count 和 x 按通常方式声明为整数变量。在下一行，变量 intPtr 被声明为“指向 int 类型的指针”。请注意，这两行声明可以合并为一行：

```
int count = 10, x, *intPtr;
```

