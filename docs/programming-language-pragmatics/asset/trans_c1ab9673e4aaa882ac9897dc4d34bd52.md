

实现并不总是能够兼顾。许多易于编译的特性（例如，goto 语句）充其量也只有可疑的价值。我们还将看到几个非常有用且（概念上）简单的特性的示例，例如垃圾回收（第 8.5.3 节）和统一（第 7.2.4、7.3.2 和 12.2.1 节），它们的实现相当复杂。

## 3.10 练习

### 3.1
在你喜爱的编程语言及其实现中，指出下列每个决定的绑定时间（语言设计时、程序链接时、程序开始执行时等）。对你认为存在歧义的答案进行解释。

- 内置函数的数量（数学、类型查询等）
- 与特定变量引用（使用）对应的变量声明
- 常量（字面量）字符串允许的最大长度
- 作为参数传递的子程序的引用环境
- 特定库例程的地址
- 程序代码和数据占用的总空间

### 3.2
在 Fortran 77 中，局部变量通常被静态分配。在 Algol 及其后代语言（例如 Ada 和 C）中，它们通常被分配在栈上。在 Lisp 中，它们通常至少部分地分配在堆上。是什么导致了这些差异？给出一个 Ada 或 C 程序的示例，如果局部变量被静态分配，该程序将无法正确工作。给出一个 Scheme 或 Common Lisp 程序的示例，如果局部变量被分配在栈上，该程序将无法正确工作。

### 3.3
给出两个示例，说明即使有足够信息尽早绑定，推迟实现决策的绑定也可能有意义。

### 3.4
给出你熟悉的编程语言中三个具体示例，其中变量是存活的但不在作用域内。

### 3.5
考虑以下伪代码：

```
1. procedure main()
2.    a : integer := 1
3.       b : integer := 2
4. procedure middle()
5.       b : integer := a
6. procedure inner()
7.          print a, b
8.     a : integer := 3
9.     -- body of middle
10.    inner()
11.    print a, b
12.    -- body of main
13.    middle()
14.    print a, b
```

假设这是一种具有 C 语言声明顺序规则（但带有嵌套子程序）的语言的代码——也就是说，名称必须在使用前声明，并且名称的作用域从其声明延伸到块的末尾。在每个 print 语句处，指出引用环境中 a 和 b 的哪些声明。程序打印什么（或者编译器是否会识别出静态语义错误）？对 C#（名称必须在使用前声明，但名称的作用域是其声明所在的整个块）和 Modula-3（名称可以按任何顺序声明，并且其作用域是其声明所在的整个块）的声明顺序规则重复此练习。

### 3.6
考虑以下伪代码，假设有嵌套子程序和静态作用域：

```
procedure main()
    g : integer
    procedure B(a : integer)
        x : integer
        procedure A(n : integer)
            g = n
        procedure R(m : integer)
            write-integer(x)
            x /:= 2  -- integer division
            if x > 1
                R(m + 1)
            else
                A(m)
        -- body of B
        x := a * a
        R(1)
    -- body of main
    B(3)
    write-integer(g)
```

- (a) 这个程序打印什么？

- (b) 当 A 刚刚被调用时，显示栈上的帧。对于每个帧，显示静态链接和动态链接。

- (c) 解释 A 如何找到 g。

### 3.7
作为 MumbleTech.com 开发团队的一员，Janet 为 C 语言编写了一个列表操作库，其中包含图 3.16 中的代码等内容。

```
typedef struct list_node {
    void* data;
    struct list_node* next;
} list_node;

list_node* insert(void* d, list_node* L) {
    list_node* t = (list_node*) malloc(sizeof(list_node));
    t->data = d;
    t->next = L;
    return t;
}

list_node* reverse(list_node* L) {
    list_node* rtn = 0;
    while (L) {
        rtn = insert(L->data, rtn);
        L = L->next;
    }
    return rtn;
}

void delete_list(list_node* L) {
    while (L) {
        list_node* t = L;
        L = L->next;
        free(t->data);
        free(t);
    }
}
```

图 3.16 练习 3.7 的列表管理例程。

- (a) 习惯于 Java 的新团队成员 Brad 在程序的主循环中包含了以下代码：

```
list_node* L = 0;
while (more_widgets()) {
    L = insert(next_widget(), L);
}
L = reverse(L);
```

不幸的是，运行一段时间后，Brad 的程序总是内存耗尽并崩溃。解释哪里出了问题。

- (b) 在 Janet 耐心地向他解释问题后，Brad 再次尝试：

```
list_node* L = 0;
while (more_widgets()) {
    L = insert(next_widget(), L);
}
list_node* T = reverse(L);
delete_list(L);
L = T;
```

这似乎解决了内存不足的问题，但程序以前能产生正确结果（在内存耗尽之前），现在其输出却奇怪地损坏了，Brad 又回去向 Janet 寻求建议。这次她会告诉他什么？

### 3.8
用 C 语言重写图 3.6 和 3.7。你需要使用单独编译来实现名称隐藏。

### 3.9
考虑以下 C 代码片段：

```
{ int a, b, c;
   ...
   { int d, e;
       ...
       { int f;
           ...
       }
       ...
   }
   ...
   { int g, h, i;
       ...
   }
...
}
```

- (a) 假设每个整数变量占用四个字节。此代码中的变量总共需要多少空间？

- (b) 描述编译器可以使用的一种算法，为任意嵌套块的变量分配栈帧偏移量，以尽量减少所需的总空间。

### 3.10
考虑设计一个使用静态分配子程序局部变量的 Fortran 77 编译器。在前一个问题的解决方案基础上，描述一种算法以尽量减少这些变量所需的总空间。你可能会发现构建一个调用图数据结构很有帮助，其中每个节点代表一个子程序，每个有向弧表示尾部的子程序有时可能会调用头部的子程序。

### 3.11
考虑以下伪代码：

```
procedure P(A, B : real)
    X : real
    procedure Q(B, C : real)
        Y : real
        ...
    procedure R(A, C : real)
        Z : real
        ...
        ... -- (*)
```

假设静态作用域，标记为 (*) 的位置的引用环境是什么？

### 3.12
编写一个简单的 Scheme 程序，根据使用 let、let* 或 letrec 来声明给定名称集，显示三种不同的行为。（提示：为了充分利用 letrec，你可能希望你的名称是函数 [lambda 表达式]。）

### 3.13
考虑以下 Scheme 程序：

```
(define A
  (lambda ()
    (let* ((x 2)
           (C (lambda (P)
                (let ((x 4))
                  (P))))
           (D (lambda ()
                (x)))
           (B (lambda ()
                (let ((x 3))
                  (C D)))))
      (B))))
```

这个程序打印什么？如果 Scheme 使用动态作用域和浅绑定，它会打印什么？动态作用域和深绑定呢？解释你的答案。

### 3.14
考虑以下伪代码：

```
x : integer -- global
procedure set-x(n : integer)
    x := n
procedure print.x
write.integer(x)
procedure first()
set.x(1)
print.x()
procedure second()
x : integer
set.x(12)
print.x()
set.x(0)
first()
print.x()
second()
print.x()
```

如果语言使用静态作用域，这个程序打印什么？使用动态作用域时打印什么？为什么？

### 3.15

支持动态作用域的主要论点是它有助于子程序的定制。例如，假设我们有一个库例程 print_integer，它能够以多种进制（十进制、二进制、十六进制等）打印其参数。再假设我们希望该例程大多数时间使用十进制表示法，只在少数特殊情况下使用其他进制：我们不希望在每个单独的调用中都显式指定进制。我们可以通过动态作用域来实现这一结果，让 print_integer 从非局部变量 print_base 获取其进制。我们可以通过声明一个变量 print_base 并在执行早期遇到的作用域中将其值设置为 10 来建立默认行为。然后，任何时候我们想临时更改进制，都可以写

```
begin --- nested block
print.base := 16 --- use hexadecimal
print.integer(n)
```

这个论点的问题在于，通常有其他方法可以在不使用动态作用域的情况下实现相同的效果。为 print_integer 示例描述至少两种方法。

### 3.16

如第 3.6.3 节所述，C# 对一等子程序具有异常复杂的支持。其中，它允许从匿名嵌套方法实例化委托，并在此类委托可能需要局部变量和参数时赋予它们无限的生存期。考虑以下 C# 程序中这些特性的影响：

