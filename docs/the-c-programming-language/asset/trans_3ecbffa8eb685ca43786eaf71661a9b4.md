
注意，`Result_of` 可以区分 `Fct::operator()` 的两个版本。奇怪的是，非成员函数并不适用这一点。例如：

```cpp
int f();
string f(int);
Result_of<decltype(&f)()> r1 = 7;      // error: no overload resolution for pointer to function
```

遗憾的是，我们不会为函数指针执行重载解析，但我为什么以如此迂回的方式使用 `Result_of`，而不是：

```cpp
Result_of<f> r1 = 7;                  // error: no argument specification,
                                      // and f is a function rather than a type
Result_of<f(int)> r1 = 7;             // error: the argument to Result_of must be a type
Result_of<decltype(f)()> r2 = 7;      // error: decltype(f) is a function type
                                      // rather than a pointer to function type
Result_of<decltype(f)()> r3 = 7;      // OK: r3 is an int
```

自然，`Result_of` 通常出现在模板中，在那里我们无法轻易地在程序文本中查找答案。例如：

```cpp
template<typename F, typename A>
auto temp1(F, A a) -> Result_of<F(A)>
{
    // ...
}

void fct()
{
    temp1(f,1);
    temp1(fx,'a');
    temp1(Fct(),"Ulysses");
}
```

注意，函数 `f` 在调用中被转换为函数指针，因此 `Result_of` 中对函数指针的依赖并不像乍看之下那么奇怪。

| declval() (§iso.20.2.4) | |
| --- | --- |
| `declval<T>()` | 为 `T` 返回一个右值：`typename add_rvalue_reference<T>::type`；绝不要使用 `declval` 的返回值 |

`declval()` 类型函数在标准库中很不寻常，因为它实际上是一个函数（用户无需包装它）。它返回一个绝不能使用的值。其意图是在需要类型为 `X` 的变量的类型的地方，将 `declval<X>` 用作类型。例如：

```cpp
template<typename T, size_t N>
void swap(array& y) noexcept(noexcept(swap(declval<T&>(), declval<T&>())))
{
    for (int i=0; i<y.size(); ++i)
        swap((*this)[i],y[i]);
}
```

另请参见 `common_type` 的定义。

## 35.5 小型实用工具

这些实用工具规模虽小，但重要性并不小。它们不适合归入更大的分组。

### 35.5.1 move() 和 forward()

在 `<utility>` 中，我们找到一些最有用的小函数：

| Other Transformations (§iso.20.9.7.6) | |
| --- | --- |
| `x2=forward(x)` | x2 是右值；x 可能不是左值；noexcept |
| `x2=move(x)` | x2 是右值；noexcept |
| `x2=move_if_noexcept(x)` | 如果 x 可以移动，则 x2=move(x)；否则 x2=x；noexcept |

`move()` 只是转换为右值：

```cpp
template<typename T>
Remove_reference<T>&& move(T&& t) noexcept
{
    return static_cast<Remove_reference<T>&&>(t);
}
```

在我看来，`move()` 本应被称为 `rvalue()`，因为它实际上并没有移动任何东西。相反，它为参数产生一个右值，以便可以从中移动所引用的对象。

`move()` 用于告诉编译器某个对象在上下文中将不再使用，以便可以移动其值并留下一个空对象。最简单的示例是 `swap()` 的实现（§35.5.2）。

`forward()` 仅从右值产生右值：

```cpp
template<typename T>
T&& forward(Remove_reference<T>& t) noexcept
{
    return static_cast<T&&>(t);
}

template<typename T>
T&& forward(Remove_reference<T>&& t) noexcept
{
    static_assert(!Is_lvalue_reference<T>,"forward of lvalue");
    return static_cast<T&&>(t);
}
```

这一对 `forward()` 函数应始终一起可用，并且它们之间的选择应通过重载解析完成。在这种情况下，任何左值都进入第一个版本，每个右值都进入第二个版本。例如：

```cpp
int i = 7;
forward(i);        // call first version
forward(7);        // call second version
```

该断言是为那些聪明反被聪明误的程序员准备的，他们会用显式模板参数和左值调用第二个版本。

`forward()` 的典型用途是将参数从一个函数“完美转发”到另一个函数（§23.5.2.1；§28.6.3）。标准库中的 `make_shared<T>(x)`（§34.3.2）就是一个很好的例子。

当意图是通过移动操作“窃取”对象的表示时，使用 `move()`；用于转发时，使用 `forward()`。因此，`forward(x)` 是安全的，而 `move(x)` 会标记 `x` 以供销毁，因此应谨慎使用 `move(x)`。在 `move(x)` 之后，对 `x` 唯一安全的使用是销毁或作为赋值的目标。显然，特定类型可以提供进一步的保证，理想情况下类的不变性会保持完整。然而，除非你真的了解，否则不要依赖这一点。

### 35.5.2 `swap()`

在 `<utility>` 中，标准库提供了一个通用的 `swap()` 以及针对内置数组的特化：

| Other Transformations (§iso.20.2.2) | |
| --- | --- |
| `swap(x,y)` | 交换 `x` 和 `y` 的值；`x` 和 `y` 以非 `const` 引用传递；如果 `x` 和 `y` 的复制操作是 `noexcept`，则为 `noexcept` |
| `swap(a1n,a2n)` | `a1n` 和 `a2n` 以数组引用传递：`T(&)[N]`；如果 `*a1n` 和 `*a2n` 的复制操作是 `noexcept`，则为 `noexcept` |

相对明显的 `swap()` 实现是：

```cpp
template<typename T>
void swap(T& a, T& b) noexcept(is_nothrow_move_constructible<T>()
    && is_nothrow_move_assignable<T>())
{
    T tmp {move(a)};
    a = move(b);
    b = move(tmp);
}
```

这意味着 `swap()` 不能用于交换右值：

```cpp
vector<int> v1 {1,2,3,4};
swap(v1,vector<int>{});        // error: second argument is an rvalue
v1.clear();                    // if clearer (less obscure)
```

### 35.5.3 关系运算符

在 `<utility>` 中，我们在子命名空间 `rel_ops` 中找到了适用于任意类型的关系运算符：

| Relational Operators in `std::rel_ops` (§iso.20.2.1) | |
| --- | --- |
| `x!=y` | `!(x==y)` |
| `x>y` | `y<x` |
| `x<=y` | `!(y<x)` |
| `x>=y` | `!(x<y)` |

这要求程序员已确保 `x==y` 和 `x<y` 可以工作。

例如：

```cpp
struct Val {
    double d;
    bool operator==(Val v) const { return v.d==d; }
};
```

```cpp
void my_algo(vector<Val>& vv)
{
    using namespace std::rel_ops;

    for (int i=0; i<vv.size(); ++i)
        if (v>vv[i]) vv[i]=abs(vv[i]); // OK: > from rel_ops
}
```

在不污染命名空间的情况下使用 `rel_ops` 可能很困难。特别是：

```cpp
namespace Mine {
    struct Val {
        double d;
        bool operator==(Val v) const { return v.d==d; }
    };

    using namespace std::rel_ops;
}
```

这可能会使 `rel_ops` 中完全通用的模板被参数依赖查找（§14.2.4）找到，并应用于可能不合适的类型。更安全的方法是将 `using-directives` 放在局部作用域中。

### 35.5.4 比较和哈希 `type_info`

在 `<typeindex>` 中，标准库提供了比较和哈希 `type_index` 的支持。`type_index` 是从 `type_info`（§22.5）创建的，专门用于允许此类比较和哈希。

| type_index Operations (§iso.20.13) | |
| --- | --- |
| tp 是指向由 type_index 表示的 type_info 的指针 | |
| type_index ti {tinf}; | ti 表示 type_info tinf；noexcept |
| ti==ti2 | ti 和 ti2 表示同一个 type_info：ti.tip==ti2.tip；noexcept |
| ti!=ti2 | !(ti==ti2)；noexcept |
| ti<ti2 | ti.tip->before(ti2.tip)；noexcept |
| ti<=ti2 | !ti2.tip->before(ti.tip)；noexcept |
| ti>ti2 | ti2.tip->before(ti.tip)；noexcept |
| ti>=ti2 | !ti.tip->before(ti2.tip)；noexcept |
| n=ti.hash_code() | n=ti.tip->hash_code() |
| p=ti.name() | p = ti.tip->name() |
| hash<type_index> | hash 的特化（§31.4.3.4） |

例如：

```cpp
unordered_map<type_index, type_info*> types;
// ...
types[type_index(something)] = &typeid(something);
```

## 35.6 建议

- [1] 使用 `<chrono>` 设施（例如 `steady_clock`、`duration` 和 `time_point`）进行计时；§35.2。
- [2] 优先使用 `<chrono>` 设施而非 `<ctime>` 设施；§35.2。
- [3] 使用 `duration_cast` 获取以已知时间单位表示的时长；§35.2.1。
- [4] 使用 `system_clock::now()` 获取当前时间；§35.2.3。
- [5] 你可以在编译时查询类型的属性；§35.4.1。
- [6] 仅当 `obj` 的值不能再次使用时，才使用 `move(obj)`；§35.5.1。
- [7] 使用 `forward()` 进行转发；§35.5.1。

