
内存可能可用于其他用途；它是“空闲”的。我们可以在图形中说明这一点：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_625_0.png)

C++ 语言通过一个名为 new 的运算符提供这个“自由存储区”（也称为堆）。例如：

```
double* p = new double[4]; // allocate 4 doubles on the free store
```

这要求 C++ 运行时系统在自由存储区上分配四个 double，并将指向第一个 double 的指针返回给我们。我们使用该指针来初始化指针变量 p。我们可以在图形中表示这一点：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_625_1.png)

new 运算符返回指向它创建的对象的指针。如果它创建了多个对象（数组），则返回指向这些对象中第一个的指针。如果该对象的类型是 X，则 new 返回的指针类型为 X*。例如：

```
char* q = new double[4]; // error: double* assigned to char*
```

new 返回一个指向 double 的指针，而 double 不是 char，因此我们不应该（也不能）将其赋给指向 char 的变量 q。

### 17.4.1 自由存储区分配

我们通过 new 运算符请求在自由存储区上分配内存：

- new 运算符返回指向所分配内存的指针。
- 指针值是内存第一个字节的地址。
- 指针指向指定类型的对象。
- 指针不知道它指向多少个元素。

new 运算符可以分配单个元素或元素序列（数组）。例如：

```
int* pi = new int;        // allocate one int
int* qi = new int[4];     // allocate 4 ints (an array of 4 ints)

double* pd = new double;  // allocate one double
double* qd = new double[n]; // allocate n doubles (an array of n doubles)
```

请注意，分配的对象数量可以是一个变量。这一点很重要，因为它允许我们在运行时选择要分配多少个对象。如果 n 为 2，则得到

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_626_0.png)

指向不同类型对象的指针是不同的类型。例如：

```
pi = pd;    // error: can't assign a double* to an int*
pd = pi;    // error: can't assign an int* to a double*
```

为什么呢？毕竟，我们可以将 int 赋给 double，也可以将 double 赋给 int。原因是 [] 运算符。它依赖于元素类型的大小来确定在哪里查找元素。例如，qi[2] 在内存中比 qi[0] 靠后两个 int 的大小，qd[2] 在内存中比 qd[0] 靠后两个 double 的大小。如果 int 的大小与 double 的大小不同（在许多计算机上确实如此），如果我们允许 qi 指向为 qd 分配的内存，可能会得到一些相当奇怪的结果。

这就是“实际解释”。理论解释很简单：“允许将不同类型的指针相互赋值将导致类型错误。”

### 17.4.2 通过指针访问

除了在指针上使用解引用运算符 * 之外，我们还可以使用下标运算符 []。例如：

```
double* p = new double[4]; // allocate 4 doubles on the free store
double x = *p; // read the (first) object pointed to by p
double y = p[2]; // read the 3rd object pointed to by p
```

不出所料，下标运算符从 0 开始计数，就像 vector 的下标运算符一样。因此 p[2] 指向第三个元素；p[0] 是第一个元素，所以 p[0] 与 *p 完全相同。[] 和 * 运算符也可用于写入：

```
*p = 7.7; // write to the (first) object pointed to by p
p[2] = 9.9; // write to the 3rd object pointed to by p
```

指针指向内存中的一个对象。“内容”运算符（也称为解引用运算符）允许我们读写指针 p 所指向的对象：

```
double x = *p; // read the object pointed to by p
*p = 8.8; // write to the object pointed to by p
```

当应用于指针时，[] 运算符将内存视为一系列对象（由指针声明指定的类型），第一个对象由指针 p 指向：

```
double x = p[3]; // read the 4th object pointed to by p
p[3] = 4.4; // write to the 4th object pointed to by p
double y = p[0]; // p[0] is the same as *p
```

就这些。没有检查，没有实现上的巧妙之处，只是对计算机内存的简单访问：

| p[0]: | p[1]: | p[2]: | p[3]: |
| :--- | :--- | :--- | :--- |
| 8.8 | | 9.9 | 4.4 |

这正是我们实现 vector 所需的访问内存的简单且最优高效的机制。

### 17.4.3 范围

指针的主要问题是指针“不知道”它指向多少个元素。考虑：

```
double* pd = new double[3];
pd[2] = 2.2;
pd[4] = 4.4;
pd[-3] = -3.3;
```

pd 有第三个元素 pd[2] 吗？它有第五个元素 pd[4] 吗？如果我们查看 pd 的定义，会发现答案分别是“是”和“否”。但是，编译器不知道这一点；它不会跟踪指针值。我们的代码将简单地访问内存，仿佛我们分配了足够的内存。它甚至会访问 pd[-3]，仿佛 pd 指向位置之前三个 double 的位置也是我们分配的一部分：

| pd[-3]: | pd[-2]: | pd[-1]: | pd[0]: | pd[1]: | pd[2]: | pd[3]: | pd[4]: |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| -3.3 | | | | | 2.2 | | 4.4 |

我们不知道标记为 pd[-3] 和 pd[4] 的内存位置用于什么。但是，我们知道它们本不打算作为 pd 指向的三个 double 数组的一部分使用。很可能，它们是其他对象的一部分，而我们就在上面乱写。这不是个好主意。事实上，这通常是个灾难性的糟糕主意：“灾难性”指的是“我的程序神秘崩溃”或“我的程序输出错误”。大声说出来听听；这听起来一点都不好。我们会不遗余力地避免这种情况。越界访问特别棘手，因为程序中看似无关的部分会受到影响。越界读取会给我们一个“随机”值，该值可能取决于某些完全无关的计算。越界写入可以将某个对象置于“不可能”的状态，或者简单地给它一个完全意外且错误的值。此类写入通常在发生很久后才会被发现，因此特别难以找到。更糟糕的是：用略有不同的输入两次运行带有越界错误的程序，可能会得到不同的结果。这种类型的错误（“瞬态错误”）是最难找到的错误之一。

我们必须确保不会发生这种越界访问。我们使用 vector 而不是直接使用 new 分配的内存的原因之一是，vector 知道自己的大小，因此它（或我们）可以轻松防止越界访问。

使防止越界访问变得困难的一件事是，我们可以将一个 double* 赋给另一个 double*，而不管它们各自指向多少个对象。指针确实不知道它指向多少个对象。

例如：

```
double* p = new double;        // allocate a double
double* q = new double[1000];  // allocate 1000 doubles

q[700] = 7.7;                  // fine
q = p;                         // let q point to the same as p
double d = q[700];             // out-of-range access!
```

在这里，仅三行代码，q[700] 就指向了两个不同的内存位置，最后一次使用是越界访问，很可能导致灾难。

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_629_0.png)

到现在，我们希望你在问：“但是指针为什么不能记住大小呢？”显然，我们可以设计一个正好做到这一点的“指针”——vector 几乎就是这样，如果你查阅 C++ 文献和库，你会发现许多“智能指针”来弥补底层内置指针的弱点。但是，在某个地方我们需要触及硬件层面并理解对象是如何寻址的——机器地址“不知道”它寻址的是什么。此外，理解指针对于理解大量现实世界代码至关重要。

### 17.4.4 初始化

一如既往，我们希望确保在使用对象之前已为其赋值；也就是说，我们希望确保我们的指针已初始化，并且它们指向的对象也已初始化。考虑：

```
double* p0;                    // uninitialized: likely trouble
double* p1 = new double;       // get (allocate) an uninitialized double
double* p2 = new double(5.5);  // get a double initialized to 5.5
double* p3 = new double[5];    // get (allocate) 5 uninitialized doubles
```

显然，声明 p0 而不初始化它就是自找麻烦。考虑：

```
*p0 = 7.0;
```
