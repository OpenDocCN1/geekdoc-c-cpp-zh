
在维护过程中添加新的枚举值时，很容易出现这样的错误。对"不可能"的枚举值进行测试最好单独进行。

### 9.4.2.1 case 中的声明

在 `switch` 语句的块内声明变量是可能的，而且很常见。但是，不能绕过初始化。例如：

```cpp
void f(int i)
{
    switch (i) {
    case 0:
        int x;          // uninitialized
        int y = 3;      // error: declaration can be bypassed (explicitly initialized)
        string s;       // error: declaration can be bypassed (implicitly initialized)
    case 1:
        ++x;            // error: use of uninitialized object
        ++y;
        s = "nasty!";
    }
}
```

在这里，如果 `i==1`，执行线程将绕过 `y` 和 `s` 的初始化，因此 `f()` 无法编译。遗憾的是，由于 `int` 不需要初始化，`x` 的声明不算错误。然而，使用它是错误的：我们读取了一个未初始化的变量。遗憾的是，编译器通常只对使用未初始化变量给出警告，无法可靠地捕获所有此类误用。像往常一样，避免使用未初始化的变量（§6.3.5.1）。

如果我们需要在 `switch` 语句中使用变量，可以通过将其声明和使用包含在一个块中来限制其作用域。例如，参见 §10.2.1 中的 `prim()`。

### 9.4.3 条件中的声明

为了避免意外误用变量，通常最好将变量引入尽可能小的作用域。特别地，通常最好推迟局部变量的定义，直到能够为其提供初始值。这样，就不会因为在为变量赋初始值之前使用它而陷入麻烦。

这两条原则最优雅的应用之一是在条件中声明变量。考虑：

```cpp
if (double d = prim(true)) {
    left /= d;
    break;
}
```

在这里，`d` 被声明并初始化，初始化后 `d` 的值被作为条件的值进行测试。`d` 的作用域从声明处延伸到条件所控制的语句的末尾。例如，如果 `if` 语句有一个 `else` 分支，那么 `d` 在两个分支中都在作用域内。

显而易见且传统的替代方法是在条件之前声明 `d`。然而，这就（字面意义上）为在 `d` 初始化之前或在其预期有效生命结束之后使用 `d` 打开了作用域：

```cpp
double d;
// ...
d = 2; // oops!
if (...) {
    if (d = prim(true)) {
        left = d;
        break;
    }
}
// ...
d = 2.0; // If two unrelated uses of d
```

除了在条件中声明变量在逻辑上的好处之外，这样做还能产生最紧凑的源代码。

条件中的声明必须声明并初始化单个变量或 `const`。

## 9.5 迭代语句

循环可以表示为 for 语句、while 语句或 do 语句：

```cpp
while ( condition ) statement
do statement while ( expression ) ;
for ( for-init-statement condition_opt expression_opt ) statement
for ( for-declaration : expression ) statement
```

`for-init-statement` 必须是一个声明或一个 `expression-statement`。注意两者都以分号结尾。

`for` 语句的语句（称为*受控语句*或*循环体*）会被反复执行，直到条件变为 `false`，或者程序员以其他方式跳出循环（例如 `break`、`return`、`throw` 或 `goto`）。

更复杂的循环可以表示为算法加 lambda 表达式（§11.4.2）。

### 9.5.1 范围 for 语句

最简单的循环是范围 for 语句；它只是让程序员能够访问一个范围中的每个元素。例如：

```cpp
int sum(vector<int>& v)
{
    int s = 0;
    for (int x : v)
        s += x;
    return s;
}
```

`for (int x : v)` 可以读作"对范围 v 中的每个元素 x"，或者简单读作"对 v 中的每个 x"。v 的元素按从第一个到最后一个的顺序被访问。

命名元素的变量（这里是 x）的作用域是 for 语句。

冒号后的表达式必须表示一个序列（一个范围）；也就是说，它必须产生一个值，我们可以对该值调用 `begin()` 和 `end()` 或 `begin(v)` 和 `end(v)` 来获得迭代器（§4.5）：

-   [1] 编译器首先查找成员 `begin` 和 `end` 并尝试使用它们。如果找到的 `begin` 或 `end` 不能用作范围（例如，因为成员 `begin` 是一个变量而不是函数），那么范围 for 就是错误的。
-   [2] 否则，编译器会在外围作用域中查找 `begin/end` 成员对。如果没有找到，或者找到的东西无法使用（例如，因为 `begin` 不接受序列类型的参数），那么范围 for 就是错误的。

对于内置数组 `T v[N]`，编译器使用 `v` 和 `v+n` 作为 `begin(v)` 和 `end(v)`。`<iterator>` 头文件为内置数组和所有标准库容器提供 `begin(c)` 和 `end(c)`。对于我们自行设计的序列，我们可以像标准库容器那样定义 `begin()` 和 `end()`（§4.4.5）。

示例中引用当前元素的受控变量 `x`，在使用等价的 for 语句时等价于 `*p`：

```cpp
int sum2(vector<int>& v)
{
    int s = 0;
    for (auto p = begin(v); p!=end(v); ++p)
        s+=*p;
    return s;
}
```

如果你需要在范围 for 循环中修改元素，元素变量应该是一个引用。例如，我们可以像这样递增向量的每个元素：

```cpp
void incr(vector<double>& v)
{
    for (double& x : v)
        ++x;
}
```

对于可能很大的元素，引用也是合适的，因为将它们复制到元素值可能代价高昂。例如：

```cpp
template<class T> T accum(vector<T>& v)
{
    T sum = 0;
    for (const T& x : v)
        sum += x;
    return sum;
}
```

注意，范围 for 循环是一个刻意保持简单的构造。例如，使用它你无法同时触及两个元素，也无法有效地同时遍历两个范围。为此我们需要通用的 for 语句。

### 9.5.2 for 语句

还有一种更通用的 for 语句，允许对迭代进行更大的控制。循环变量、终止条件以及更新循环变量的表达式都明确地"预先"呈现在同一行上。例如：

```cpp
void f(int v[], int max)
{
    for (int i = 0; i<max; ++i)
        v[i] = i+i;
}
```

这等价于

```cpp
void f(int v[], int max)
{
    int i = 0;        // introduce loop variable
    while (i<max) {   // i) test termination condition
        v[i] = i+i;   // ii) execute the loop body
        ++i;          // iii) increment loop variable
    }
}
```

可以在 for 语句的初始化部分声明变量。如果该初始化部分是一个声明，那么它引入的变量（或变量们）在作用域内直到 for 语句结束。

在 for 循环中，受控变量应该使用什么类型并不总是显而易见的，因此 `auto` 常常很方便：

```cpp
for (auto p = begin(c); p!=end(c); ++p) {
    // ... use iterator p for elements in container c ...
}
```

如果需要在退出 for 循环之后知道索引的最终值，那么索引变量必须在 for 循环之外声明（例如，参见 §9.6）。

如果不需要初始化，初始化语句可以为空。

如果省略了本应递增循环变量的表达式，我们就必须在别处更新某种形式的循环变量，通常在循环体中。如果循环不属于简单的"引入循环变量、测试条件、更新循环变量"那一类，那么通常最好用 while 语句来表达。不过，请看这个优雅的变体：

```cpp
for (string s; cin>>s;)
    v.push_back(s);
```

在这里，读取和终止测试被合并到 `cin>>s` 中，因此我们不需要显式的循环变量。另一方面，使用 for 而不是 while，使我们能够将"当前元素" s 的作用域限制在循环本身（for 语句）内。

for 语句也适用于表达没有显式终止条件的循环：

```cpp
for (;;) {   // "forever"
    // ...
}
```
