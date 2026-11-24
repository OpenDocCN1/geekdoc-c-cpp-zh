

![](img/2f70687b46b1c97cd2f65c31b526af4b_606_0.png)

### 图 11.19 代码段执行后的内存图片

使用前面的示例，我们可以用以下语句释放 intPtr、patientPtr 和 patientArray 指向的动态数据：

- `delete intPtr;`: 将 intPtr 指向的 int 变量返回到自由存储区以供重复使用
- `delete patientPtr;`: 将 patientPtr 指向的结构体变量返回到自由存储区以供重复使用
- `delete [] patientArray;`: 将 patientArray 指向的数组返回到自由存储区以供重复使用

执行这些语句后，intPtr、patientPtr 和 patientArray 指向的值未定义；也就是说，它们可能包含已释放的数据，也可能不包含。在再次使用这些指针之前，必须为它们赋予新值（即，将新内存地址存储到其中）。

在熟练掌握 new 和 delete 运算符之前，准确发音以下语句很重要：

```
delete intPtr;
```

不要说“Delete intPtr”，最好说“Delete the value to which intPtr points.” delete 操作并不删除指针；它删除的是指针所指向的值。

使用 delete 运算符时，应牢记两条规则：

- 1. 对 NULL 指针应用 delete 没有害处；该操作仅无效。
- 2. 除规则 1 外，delete 运算符只能应用于之前从 new 运算符获得的指针值。

第二条规则很重要。如果将 delete 应用于不在自由存储区中的任意内存地址，结果是未定义的，可能会非常不愉快。

内存泄漏 当动态数据被分配但从未释放时，可用内存空间丢失的现象。

new 运算符允许你仅在需要时创建变量。当你使用完动态变量后，应该将其删除。在不再需要动态变量时保留它们是适得其反的——这种情况称为内存泄漏。如果内存泄漏发生得太频繁，你可能会耗尽内存。

让我们看看使用动态数据的另一个示例。

```
int* ptr1 = new int; // Create a dynamic variable
int* ptr2 = new int; // Create a dynamic variable
*ptr2 = 44; // Assign a value to a dynamic variable
*ptr1 = *ptr2; // Copy one dynamic variable to another
ptr1 = ptr2; // Copy one pointer to another
delete ptr2; // Destroy a dynamic variable
```

以下是每条语句效果的更详细描述：

```
int* ptr1 = new int;
int* ptr2 = new int;
```

创建一对 int 类型的动态变量，并将它们的位置存储到 ptr1 和 ptr2 中。动态变量的值未定义，尽管指针变量现在有值（参见图 11.20A）。

![](img/2f70687b46b1c97cd2f65c31b526af4b_607_0.png)

初始条件

![](img/2f70687b46b1c97cd2f65c31b526af4b_607_1.png)

图 11.20A 和 B 示例代码段的结果

```
*ptr1 = *ptr2;
```

```
ptr1 = ptr2;
```

![](img/2f70687b46b1c97cd2f65c31b526af4b_608_0.png)

![](img/2f70687b46b1c97cd2f65c31b526af4b_608_1.png)

```
delete ptr2;
```

![](img/2f70687b46b1c97cd2f65c31b526af4b_608_2.png)

图 11.20C、D 和 E 示例代码段的结果

- `*ptr2 = 44;`: 将值 44 存储到 `ptr2` 指向的动态变量中（参见图 11.20B）。
- `*ptr1 = *ptr2;`: 将动态变量 `*ptr2` 的内容复制到动态变量 `*ptr1` 中（参见图 11.20C）。
- `ptr1 = ptr2;`: 将指针变量 `ptr2` 的内容复制到指针变量 `ptr1` 中（参见图 11.20D）。
- `delete ptr2;`: 将动态变量 `*ptr2` 返回到自由存储区以供重复使用。`ptr2` 的值未定义（参见图 11.20E）。

在图 11.20d 中，请注意，赋值语句之前 `ptr1` 指向的变量仍然存在。然而，它无法被访问，因为没有指针指向它。这个孤立的变量称为**不可访问对象**。将不可访问对象留在自由存储区应被视为逻辑错误，并且是内存泄漏的原因。

还要注意，在图 11.20d 中，`ptr1` 现在指向一个原则上不再存在的变量。我们称 `ptr1` 为**悬空指针**。如果程序后来解引用 `ptr1`，结果将是不可预测的。所指向的值可能仍然是原始值（44），也可能是存储在那里的不同值，如果自由存储区上的该空间已被重用。

图 11.20e 中显示的两种情况——不可访问对象和悬空指针——可以通过在将 `ptr2` 赋值给 `ptr1` 之前释放 `*ptr1`，以及在释放 `*ptr2` 后将 `ptr1` 设置为 NULL 来避免。

> **不可访问对象** 自由存储区上没有任何指针指向的动态变量
> 
> **悬空指针** 指向已释放变量的指针。

```
#include <cstddef> // For NULL
```

```
int* ptr1 = new int;
int* ptr2 = new int;

*ptr2 = 44;      // Give *ptr2 the value 44
*ptr1 = *ptr2;   // Copy 44 from *ptr2 into *ptr1
delete ptr1;     // Delete copy of 44, and avoid an inaccessible object
ptr1 = ptr2;     // ptr1 points to same value of 44 as ptr2
delete ptr2;     // The shared value 44 is deleted
ptr1 = NULL;     // Avoid a dangling pointer
```

图 11.21 显示了执行此修订代码段的结果。

![](img/2f70687b46b1c97cd2f65c31b526af4b_609_0.png)

## 常量和动态数据

还有另一种方法可以避免不可访问对象问题。正如 C++ 允许我们定义其他简单类型的常量一样，指针也可以设为常量。在以下声明中，`patientPtr` 是一个常量指针，初始化为表示 `PatientRec` 类型结构体的动态内存位置的地址：

```
PatientRec* const patientPtr = new PatientRec; // patientPtr is constant
```

执行此代码后，`patientPtr` 将始终指向同一位置。我们可以通过解引用 `patientPtr` 更改该位置中存储的值，但不能为 `patientPtr` 本身赋予新值。也就是说，我们不能使其指向内存中的另一个位置。因此，它指向的位置永远不会变得不可访问。当我们对常量指针应用 `delete` 时，可以确信我们正在删除最初分配的内容，从而防止内存泄漏。

- 11.10.1 什么是动态数据？（第 579 页）
- 11.10.2 new 运算符做哪两件事？（第 579 页）
- 11.10.3 由 new 创建的变量位于何处？（第 580 页）
- 11.10.4 delete 运算符在自由存储方面做什么？（第 583 页）

## 11.11 C 风格字符串

在第 3 章中，我们介绍了 C++ `string` 数据类型及其几个相关函数，包括 `length()` 和 `size()`。在本节中，我们介绍了一种基于数组的替代字符串表示，以及特定于此实现的其他操作。

### 作为数组的字符串

如在第 1 章中所述，C++ 编程语言是一种名为 C 的旧编程语言的超集，C 语言专门用于实现 UNIX 操作系统。它专注于访问计算机硬件的低级功能，因此对 C++ `string` 等丰富数据类型支持很少。尽管如此，字符串对于程序输入和输出非常重要：它们允许用户以有意义的方式与程序交互。出于这个原因，C 提供了一种表示字符串的原始机制，即作为字符数组。因为 C++ 是 C 编程语言的超集，所以它继承了 C 对数组样式字符串表示的所有支持。

在前面的章节中，我们讨论了数组的声明和使用。_字符串_ 自然可以被视为字符数组。例如，字符串 "dogs" 可以被视为字符序列 'd', 'o', 'g', 's'。这可以轻松转录为以下 C++ 代码段：

```
char mystring[4];
mystring[0] = 'd';
mystring[1] = 'o';
mystring[2] = 'g';
mystring[3] = '\0';
```

在此，我们声明一个包含 4 个字符的数组，并为数组中的每个条目分配表示字符串 "dogs" 的字符。然后可以将 `mystring` 变量视为

