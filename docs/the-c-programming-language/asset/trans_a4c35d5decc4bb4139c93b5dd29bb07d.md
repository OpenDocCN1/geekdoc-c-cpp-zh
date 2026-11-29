
```cpp
void h()
{
    X val; // val can be modified here
    g(&val);
    // ...
}
```

使用指针时，涉及两个对象：指针本身和指针所指向的对象。在指针声明前“加上”const，会使对象（而不是指针）成为常量。要将指针本身（而不是指针所指向的对象）声明为常量，我们使用声明符运算符 *const 而不是普通的 *。例如：

```cpp
void f1(char* p)
{
    char s[] = "Gorn";
    const char* pc = s; // pointer to constant
    pc[3] = 'g'; // error: pc points to constant
    pc = p; // OK

    char *const cp = s; // constant pointer
    cp[3] = 'a'; // OK
    cp = p; // error: cp is constant

    const char *const cpc = s; // const pointer to const
    cpc[3] = 'a'; // error: cpc points to constant
    cpc = p; // error: cpc is constant
}
```

使指针成为常量的声明符运算符是 *const。不存在 const* 声明符运算符，因此出现在 * 之前的 const 被视为基类型的一部分。例如：

```cpp
char *const cp; // const pointer to char
char const* pc; // pointer to const char
const char* pc2; // pointer to const char
```

有些人觉得从右向左阅读这样的声明很有帮助，例如，“cp 是一个指向 char 的常量指针”和“pc2 是一个指向 char 常量的指针。”

通过某个指针访问时是常量的对象，通过其他方式访问时可能是可变的。这对函数参数尤其有用。通过将指针参数声明为 const，就禁止函数修改指针所指向的对象。例如：

```cpp
const char* strchr(const char* p, char c); // find first occurrence of c in p
char* strchr(char* p, char c); // find first occurrence of c in p
```

第一个版本用于元素不得修改的字符串，并返回一个不允许修改的指向 const 的指针。第二个版本用于可变字符串。

你可以将非 const 变量的地址赋给指向常量的指针，因为这样做不会带来危害。但是，常量的地址不能赋给不受限的指针，因为这会允许更改对象的值。例如：

```cpp
void f4()
{
    int a = 1;
    const int c = 2;
    const int* p1 = &c; // OK
    const int* p2 = &a; // OK
    int* p3 = &c; // error: initialization of int* with const int*
    *p3 = 7; // try to change the value of c
}
```

通过显式类型转换（§16.2.9，§11.5）显式移除指向 `const` 的指针上的限制是可能的，但通常不明智。

## 7.6 指针与所有权

资源是必须获取并在之后释放的东西（§5.2）。由 `new` 获取并由 `delete` 释放的内存（§11.2），以及由 `fopen()` 打开并由 `fclose()` 关闭的文件（§43.2），都是资源示例，其中对资源最直接的句柄是指针。这可能非常令人困惑，因为指针在程序中很容易被传递，而类型系统中没有任何东西能区分拥有资源的指针和不拥有资源的指针。考虑：

```cpp
void confused(int* p)
{
    // delete p?
}
```

```cpp
int global[7];
```

```cpp
void f()
{
    int* pn = new int{7};
    int i{7};
    int* q = &i;
    confused(pn);
    confused(q);
    confused(&global[0]);
}
```

如果 `confused()` 删除 `p`，那么对于后两次调用，程序会严重出错，因为我们不能 `delete` 不是由 `new` 分配的对象（§11.2）。如果 `confused()` 不 `delete` `p`，程序就会泄漏（§11.2.1）。在这种情况下，显然 `f()` 必须管理它在自由存储区上创建的对象的生命周期，但一般来说，在大程序中跟踪哪些内容需要被 `deleted` 需要一个简单且一致的策略。

通常，最好立即将表示所有权的指针放入资源句柄类中，例如 `vector`、`string` 和 `unique_ptr`。这样，我们就可以假定每个不在资源句柄中的指针都不是所有者，并且不得被 `deleted`。第 13 章更详细地讨论了资源管理。

## 7.7 引用

指针允许我们以较低成本传递可能大量的数据：我们只需将数据的地址作为指针值传递，而不是复制数据。指针的类型决定了通过指针可以对数据做什么。使用指针与使用对象名称在几个方面有所不同：

- 我们使用不同的语法，例如，用 -> 代替 .，用 p->m 而不是 obj.m。
- 我们可以让指针在不同时间指向不同的对象。
- 使用指针时必须比直接使用对象更小心：指针可能是 nullptr，或者指向一个不是我们预期的对象。

这些差异可能令人烦恼；例如，一些程序员觉得与 x 相比，&x 很丑陋。更糟的是，管理值不断变化的指针变量以及保护代码免受 nullptr 可能性影响可能是一项重大负担。最后，当我们想要重载一个运算符（比如 +）时，我们想写 x+y 而不是 &x+&y。解决这些问题的语言机制称为引用。与指针一样，引用是对象的别名，通常实现为保存对象的机器地址，并且与指针相比不会带来性能开销，但它与指针的不同之处在于：

- 你访问引用时使用的语法与对象名称完全相同。
- 引用始终指向它被初始化时所指向的对象。
- 不存在“空引用”，我们可以假定引用指向一个对象（§7.7.4）。

引用是对象的替代名称，是别名。引用的主要用途是为函数（尤其是重载运算符（第 18 章））指定参数和返回值。例如：

```cpp
template<class T>
class vector {
    T* elem; // ...
public:
    T& operator[](int i) { return elem[i]; } // return reference to element
    const T& operator[](int i) const { return elem[i]; } // return reference to const element
    void push_back(const T& a); // pass element to be added by reference
    // ...
};

void f(const vector<double>& v)
{
    double d1 = v[1]; // copy the value of the double referred to by v.operator[](1) into d1
    v[2] = 7; // place 7 in the double referred to by the result of v.operator[](2)
    v.push_back(d1); // if push_back() takes a reference to d1 to work with
}
```

按引用传递函数参数的想法与高级编程语言一样古老（Fortran 的第一个版本就使用了这种方式）。

为了反映左值/右值和 const/非 const 的区别，引用有三种：

- 左值引用：用于引用我们想要更改其值的对象
- const 引用：用于引用我们不想更改其值的对象（例如，常量）
- 右值引用：用于引用我们在使用之后不需要保留其值的对象（例如，临时对象）

它们统称为引用。前两者都称为左值引用。

### 7.7.1 左值引用

在类型名称中，记法 X& 表示“对 X 的引用”。它用于对左值的引用，因此通常称为左值引用。例如：

```cpp
void f()
{
    int var = 1;
    int& r = var; // r and var now refer to the same int
    int x = r; // x becomes 1

    r = 2; // var becomes 2
}
```

为了确保引用是某个东西的名称（也就是说，它绑定到一个对象），我们必须初始化引用。例如：

```cpp
int var = 1;
int& r1 = var; // OK: r1 initialized
int& r2; // error: initializer missing
extern int& r3; // OK: r3 initialized elsewhere
```

初始化引用与向引用赋值是截然不同的。尽管看起来如此，但没有任何运算符对引用进行操作。例如：

```cpp
void g()
{
    int var = 0;
    int& r (var);
    ++r;
}
```

这里，++r 并不会递增引用 r；相反，++ 应用于 r 所引用的 int，也就是 var。因此，引用的值在初始化后不能更改；它始终指向它被初始化时所表示的对象。要获取引用 r 所表示对象的指针，我们可以写 &r。因此，我们不能拥有指向引用的指针。此外，我们不能定义引用数组。从这个意义上说，引用不是对象。

引用最明显的实现方式是作为一个（常量）指针，每次使用时都对其解引用。只要记住引用不是可以像指针那样操作的对象，以这种方式思考引用并不会造成太大危害：
