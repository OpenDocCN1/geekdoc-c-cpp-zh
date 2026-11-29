

```
{
if (a>=0) return a; else return -a;
// error : if-statement in constexpr function
}
```

```
constexpr int bad3(int a)
{
sum = 0;
// error : local variable in constexpr function
for (int i=0; i<a; ++i) sum += fac(i);
// error : loop in constexpr function
return sum;
}
```

constexpr 构造函数的规则则有所不同（§10.4.3）；在那里，只允许对成员进行简单的初始化。

constexpr 函数允许递归和条件表达式。这意味着，如果你真的想的话，几乎可以把任何东西都表达为 constexpr 函数。然而，除非你把 constexpr 函数的使用限制在其所针对的相对简单的任务上，否则你会发现调试变得不必要地困难，编译时间也比你所期望的更长。

通过使用字面值类型（§10.4.3），可以定义 constexpr 函数来使用用户定义的类型。

与内联函数一样，constexpr 函数遵循 ODR（“单一定义规则”），因此不同翻译单元中的定义必须相同（§15.2.3）。你可以把 constexpr 函数看作内联函数的一种受限形式（§12.1.5）。

### 12.1.6.1 constexpr 与引用

constexpr 函数不能有副作用，因此不可能写入非局部对象。然而，只要 constexpr 函数不写入非局部对象，它就可以引用它们。

```
constexpr int ftbl[] { 1, 2, 3, 5, 8, 13 };
```

```
constexpr int fib(int n)
{
    return (n<sizeof(ftbl)/sizeof(*ftbl)) ? ftbl[n] : fib(n);
}
```

constexpr 函数可以接受引用参数。当然，它不能通过这些引用进行写入，但 const 引用参数一如既往地有用。例如，在标准库（§40.4）中我们发现：

```
template<> class complex<float> {
public:
    // ...
    explicit constexpr complex(const complex<double>&);
// ...
};
```

这使我们能够写出：

```
constexpr complex<float> z {2.0};
```

逻辑上构造出来用于保存 const 引用参数的临时变量，仅仅变成了编译器内部的一个值。

constexpr 函数返回引用或指针是可能的。例如：constexpr const int* addr(const int& r) { return &r; }

// OK

```
static const int x = 5;
```

```
constexpr const int* p1 = addr(x);
```

// OK

```
constexpr int xx = *p1; // OK
```

```
static int y;
```

```
constexpr const int* p2 = addr(y);
```

// OK

```
constexpr int yy = *p2; // error : attempt to read a variable
```

```
int* tp = addr(5);
// error : address of temporary
```

### 12.1.6.2 条件求值

在 constexpr 函数中，条件表达式里未被选取的分支不会被求值。这意味着未被选取的分支可能需要运行时求值。例如：constexpr int check(int i)

```
{
return (low<=i && i<high) ? i : throw out_of_range();
}
```

```
constexpr int low = 0;
```

```
constexpr int high = 99;
```

// ...

```
constexpr int val = check(f(x,y,z));
```

你可以把 low 和 high 想象成在编译时已知、但在设计时尚不可知的配置参数，而 f(x,y,z) 计算出某个依赖于实现的值。

### 12.1.7 [[noreturn]] 函数

形如 [[...]] 的构造称为属性（attribute），它几乎可以放在 C++ 语法的任何地方。

一般来说，属性用于指定其前面的语法实体的某种依赖于实现的特性。此外，属性可以放在声明之前。标准属性只有两个（§iso.7.6），[[noreturn]] 是其中之一，另一个是 [[carries_dependency]]（§41.3）。

在函数声明的开头放置 [[noreturn]] 表示该函数预期不会返回。例如：

```
[[noreturn]] void exit(int);
```

// exit will never return

知道某个函数不会返回，对于理解和代码生成都很有用。

如果函数尽管带有 [[noreturn]] 属性却仍然返回，其行为是未定义的。

### 12.1.8 局部变量

在函数中定义的名字通常称为*局部名*。局部变量或常量在执行线程到达其定义处时被初始化。除非声明为 **static**，否则函数的每次调用都拥有该变量自己的副本。如果局部变量被声明为 **static**，则在函数的所有调用中，将使用单个静态分配的对象（§6.4.2）来表示该变量。

它只会在执行线程第一次到达其定义处时被初始化。例如：void f(int a)

```
{
    while (a--) {
    static int n = 0;
    // initialized once
    int x = 0;
    // initialized 'a' times in each call of f())
    cout << "n ==" << n++ << ", x ==" << x++ << '\n';
    }
}
```

```
int main()
{
f(3);
}
```

这将打印：

```
n == 0, x == 0
n == 1, x == 0
n == 2, x == 0
```

静态局部变量使函数能够在多次调用之间保留信息，而无需引入可能被其他函数访问和破坏的全局变量（另见 §16.2.12）。

静态局部变量的初始化不会导致数据竞争（§5.3.1），除非你递归地进入包含它的函数，或者发生了死锁（§iso.6.7）。也就是说，C++ 实现必须用某种无锁构造（例如 call_once；§42.3.3）来保护局部静态变量的初始化。递归初始化局部静态变量的效果是未定义的。例如：

```
int fn(int n)
{
static int n1 = n;
// OK
static int n2 = fn(n-1)+1;
// undefined
return n;
}
```

静态局部变量对于避免非局部变量之间的顺序依赖很有用（§15.4.1）。

没有局部函数；如果你觉得需要一个，请使用函数对象或 lambda 表达式（§3.4.3，§11.4）。

标签（§9.6）的作用域是整个函数，与它可能处于哪个嵌套作用域无关——前提是你足够胆大去使用它。

## 12.2 参数传递

当调用一个函数时（使用后缀 ()，即所谓的调用运算符或应用运算符），会为其形参（也称为参数）留出存储空间，每个形参都由相应的实参初始化。参数传递的语义与初始化的语义相同（准确地说，是复制初始化；§16.2.6）。特别地，会检查实参的类型是否与相应形参的类型匹配，并执行所有标准的和用户定义的类型转换。除非形参（参数）是引用，否则传递给函数的是实参的副本。例如：int* find(int* first, int* last, int v)

// find x in [first:last)
{
 while (first!=last && *first!=v)
 ++first;
 return first;
}

```
void g(int* p, int* q)
{
 int* pp = find(p,q,'x');
 // ...
}
```

在这里，调用者的实参副本 p 不会被对 find() 的副本（名为 first）所做的操作所修改。指针是按值传递的。

传递数组有特殊规则（§12.2.2），传递未检查参数有一种机制（§12.2.4），指定默认参数也有一种机制（§12.2.5）。初始化列表的用法在 §12.2.3 中描述，向模板函数传递参数的方式在 §23.5.2 和 §28.6.2 中描述。

### 12.2.1 引用参数

考虑：

```
void f(int val, int& ref)
{
++val;
++ref;
}
```

当调用 f() 时，++val 递增第一个实参的局部副本，而 ++ref 递增第二个实参。考虑：

```
void g()
{
int i = 1;
int j = 1;
f(i,j);
}
```

调用 f(i,j) 将递增 j 但不递增 i。第一个参数 i 是按值传递的；第二个参数 j 是按引用传递的。如 §7.7 所述，修改按引用传递的参数的函数会使程序难以阅读，通常应当避免（但参见 §18.2.5）。不过，它也可以，

