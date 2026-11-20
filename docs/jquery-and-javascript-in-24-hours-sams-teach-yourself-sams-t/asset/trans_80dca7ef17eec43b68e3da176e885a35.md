

必须将 rIntRef 初始化为特定的整数，例如：

```
int howBig = 200;
int &rIntRef = howBig;
```

同样，你不会初始化一个指向 Cat 的引用：

```
Cat &rCatRef = Cat; // wrong
```

必须将 rCatRef 初始化为特定的 Cat 对象：

```
Cat Frisky;
Cat &rCatRef = Frisky;
```

对对象的引用使用方式与对象本身相同。成员数据和函数通过普通的类成员访问运算符 (.) 访问。与内置类型一样，引用充当对象的别名。

## 空指针和空引用

当指针未初始化，或被删除后，应将其赋值为 nullptr。这对引用不适用。事实上，引用不能为空，且指向空对象的引用的程序被视为无效程序。当程序无效时，几乎任何事情都可能发生。它可能看起来正常工作，运行时出现微不足道的错误，或者擦除硬盘上的重要文件。这些都是无效程序的可能结果。

大多数编译器对空引用并不会太在意，只有当你以某种方式尝试使用该引用时才会崩溃。然而，利用这一点并不是个好主意。当你将程序移植到另一台计算机或不同的编译器时，如果存在空引用，可能会出现神秘的错误。

## 按引用传递函数参数

在第 5 小时“调用函数”中，你了解到函数有两个限制：参数按值传递，且 return 语句只能返回一个值。

按引用向函数传递值可以克服这两个限制。在 C++ 中，按引用传递有两种方式：使用指针和使用引用。语法不同，但净效果相同：不是在函数作用域内创建副本，而是将实际原始对象传入函数。

按引用传递对象使函数能够修改被引用的对象。

清单 12.4 中的 ValuePasser 程序创建了一个 swap 函数，并按值传递其参数。

### 清单 12.4 ValuePasser.cpp 的完整文本

```
#include <iostream>
void swap(int x, int y);
int main()
{
   int x = 5, y = 10;
   std::cout << "Main. Before swap, x: " << x
             << " y: " << y << std::endl;
   swap(x,y);
   std::cout << "Main. After swap, x: " << x
             << " y: " << y << std::endl;
   return 0;
}
void swap (int x, int y)
{
   int temp;
   std::cout << "Swap. Before swap, x: " << x
             << " y: " << y << std::endl;
   temp = x;
   x = y;
   y = temp;
   std::cout << "Swap. After swap, x: " << x
             << " y: " << y << std::endl;
}
```

将显示以下输出：

```
Main. Before swap, x: 5 y: 10
Swap. Before swap, x: 5 y: 10
Swap. After swap, x: 10 y: 5
Main. After swap, x: 5 y: 10
```

该程序在 main() 中初始化两个变量，然后将它们传递给 swap() 函数，看似交换了它们。但当在 main() 中再次检查时，它们保持不变！问题在于 x 和 y 是按值传递给 swap() 的。函数中创建了局部副本，交换了这些副本，但原始值保持不变。你想要做的是按引用传递 x 和 y。

在 C++ 中解决这个问题有两种方法：可以将 swap() 的参数声明为指向原始值的指针，或者传递指向原始值的引用。

## 使 swap() 使用指针工作

当传入指针时，你传入的是对象的实际地址。因此，函数可以操作该地址处的值。

要使用指针让 swap() 更改实际值，函数应声明为接受两个 int 指针。然后，通过解引用指针，x 和 y 的值实际上会被交换。清单 12.5 中的 PointerSwap 程序演示了这一想法。

### 清单 12.5 PointerSwap.cpp 的完整文本

```
1: #include <iostream>
2:
3: void swap(int *x, int *y);
4:
5: int main()
6: {
7:    int x = 5, y = 10;
8:
9:    std::cout << "Main. Before swap, x: " << x
10:       << " y: " << y << std::endl;
11:
12:    swap(&x, &y);
13:
14:    std::cout << "Main. After swap, x: " << x
15:       << " y: " << y << std::endl;
16:
17:    return 0;
18: }
19:
20: void swap(int *px, int *py)
21: {
22:    int temp;
23:
24:    std::cout << "Swap. Before swap, *px: " << *px
25:       << " *py: " << *py << std::endl;
26:
27:    temp = *px;
28:    *px = *py;
29:    *py = temp;
30:
31:    std::cout << "Swap. After swap, *px: " << *px
32:       << " *py: " << *py << std::endl;
33: }
```

PointerSwap 程序在输出中演示了交换尝试的结果：

```
Main. Before swap, x: 5 y: 10
Swap. Before swap, *px: 5 *py: 10
Swap. After swap, *px: 10 *py: 5
Main. After swap, x: 10 y: 5
```

成功！在第 3 行，swap() 的原型已更改，以指示其两个参数将是指向 int 的指针，而不是 int 变量。变量类型和名称之间的星号表示它是一个指针。

在第 11 行调用 swap() 时，x 和 y 的地址作为参数传递。

在第 19 行，swap() 函数中声明了局部变量 temp。temp 不需要是指针；它将在函数生命周期内保存 *px 的值（即调用函数中 x 的值）。函数返回后，temp 不再需要。

在第 24 行，temp 被赋值为 *px 处的值。在第 25 行，*px 处的值被赋给 *py 处的值。在第 26 行，temp 中存储的值（即 *px 处的原始值）被放入 *py。

传递地址给 swap() 的调用函数中的值被交换了。

## 使用引用实现 swap()

前面的程序可以工作，但 swap() 函数的语法在两个方面很繁琐。首先，在 swap() 函数中反复需要解引用指针，使其容易出错且难以阅读。其次，需要在调用函数中传递变量的地址，使 swap() 的内部工作原理对其用户过于明显。

C++ 中一个有用的目标是防止函数的调用者担心它如何工作，而只需关注它做什么以及返回什么值。按指针传递将负担放在调用函数上，这不应该是它的责任。调用函数必须知道传入它想要交换的对象的地址。

理解引用语义的负担应由实现 swap 的函数承担。为了实现这一点，你使用引用。清单 12.6 中的 ReferenceSwap 程序使用引用重写了 swap() 函数。现在调用函数只需传入对象，因为参数声明为引用，所以语义是按引用传递。调用函数不需要做任何特殊的事情。

### 清单 12.6 ReferenceSwap.cpp 的完整文本

```
1: #include <iostream>
2:
3: void swap(int &x, int &y);
4:
5: int main()
6: {
7:    int x = 5, y = 10;
8:
9:    std::cout << "Main. Before swap, x: " << x
10:           << " y: " << y << std::endl;
11:    swap(x, y);
12:    std::cout << "Main. After swap, x: " << x
13:           << " y: " << y << std::endl;
14:
15:    return 0;
16: }
17: void swap(int &rx, int &ry)
18: {
19:    int temp;
20:    std::cout << "Swap. Before swap, rx: " << rx
21:           << " ry: " << ry << std::endl;
22:    temp = rx;
23:    rx = ry;
24:    ry = temp;
25:    std::cout << "Swap. After swap, rx: " << rx
26:           << " ry: " << ry << std::endl;
27: }
```

在程序的输出中，演示了交换的成功：

```
Main. Before swap, x: 5 y: 10
Swap. Before swap, rx: 5 ry: 10
Swap. After swap, rx: 10 ry: 5
Main. After swap, x: 10 y: 5
```

与指针示例一样，声明了两个变量（第 7 行），并在第 9-10 行显示它们的值。在第 11 行调用函数 swap()，但请注意传递的是 x 和 y，而不是它们的地址。调用函数只是传递变量。

当调用 swap() 时，程序执行跳转到第 17 行，在那里变量通过参数类型和名称之间的 & 被标识为引用。在第 21-22 行显示 x 和 y 的值，但请注意不需要特殊运算符。这些是原始值的别名，可以像这样使用。

