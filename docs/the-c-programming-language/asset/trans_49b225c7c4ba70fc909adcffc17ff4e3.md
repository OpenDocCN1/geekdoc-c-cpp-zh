
对于 `complex<double>`，同样的优化也适用。此外，还提供了从 `complex<float>` 和 `complex<long double>` 的转换（如 §23.4.6 所述）：

```cpp
template<>
class complex<double> {
public:
    constexpr complex(double re = 0.0, double im = 0.0);
    constexpr complex(const complex<float>&);
    explicit constexpr complex(const complex<long double>&);
    // ...
};
```

注意，这些特化构造函数是 `constexpr`，这使 `complex<double>` 成为字面量类型。我们无法对一般的 `complex<T>` 这样做。此外，该定义利用了从 `complex<float>` 到 `complex<double>` 的转换是安全的（它从不窄化）这一知识，因此我们可以有一个从 `complex<float>` 的隐式构造函数。然而，从 `complex<long double>` 的构造函数是显式的，以使窄化不太可能发生。

### 25.3.1.1 实现特化

特化可用于为特定的一组模板参数提供类模板的替代实现。在这种情况下，特化甚至可以提供一种与一般模板不同的表示。例如：

```cpp
template<typename T, int N>
class Matrix;    // N-dimensional Matrix of Ts

template<typename T>
class Matrix<T, 0> {    // specialization for N==0
    T val;
    // ...
};

template<typename T>
class Matrix<T, 1> {    // specialization for N=1
    T* elem;
    int sz;    // number of elements
    // ...
};

template<typename T>
class Matrix<T, 2> {    // specialization for N=2
    T* elem;
    int dim1; // number of rows
    int dim2; // number of columns
    // ...
};
```

## 25.3.2 主模板

当我们既有一个模板的一般定义，又有为特定模板实参集合定义实现的特化时，我们将最一般的模板称为*主模板*。主模板定义了所有特化的接口（§iso.14.5.5）。也就是说，主模板是用于确定一次使用是否有效并参与重载解析的那个模板。只有在选定主模板之后，才会考虑特化。

主模板必须在任何特化之前声明。例如：

```cpp
template<typename T>
class List<T> {
    // ...
};

template<typename T>
class List {    // error: primary template after specialization
    // ...
};
```

主模板提供的关键信息是用户必须使用它或其任何特化时必须提供的模板参数集合。如果我们为模板定义了约束检查（§24.4），那么主模板就是它该在的地方，因为概念是用户关心并且必须理解才能使用该模板的东西。例如：

```cpp
template<typename T>
class List {
    static_assert(Regular<T>(), "List<T>: T must be Regular");
    // ...
};
```

出于技术原因（因为语言并不认识约束检查究竟是什么），约束检查需要在每个特化中重复。

主模板的声明足以允许特化的定义：

```cpp
template<typename T>
class List;    // not a definition

template<typename T>
class List<T> {
    // ...
};
```

如果使用，主模板必须在某处定义（§23.7）。如果主模板从未被实例化，则无需定义。这可用于定义一个只接受固定的一组替代实参的模板。如果用户特化了一个模板，那么该特化必须在该模板以其被特化的类型使用的每个地方都在作用域内。例如：

```cpp
template<typename T>
class List {
    // ...
};

List<int> li;

template<typename T>
class List<T> {          // error: specialization used before defined
    // ...
};
```

这里，List 在 List<int> 已被使用之后才为 int 特化。

对于给定的一组模板实参，模板的每次使用都必须由同一个特化来实现，这一点至关重要。否则，类型系统就会损坏，以至于模板在不同地方的相同使用可能产生不同结果，程序中不同部分创建的对象可能不兼容。显然那将是灾难性的，因此程序员必须注意显式特化在整个程序中保持一致。原则上，实现能够检测不一致的特化，但标准并不要求它们这样做，而且有些实现也不这样做。

模板的所有特化都必须在与主模板相同的命名空间中声明。如果使用，显式声明的特化（相对于从更一般的模板生成的）也必须在某处显式定义（§23.7）。换句话说，显式特化一个模板意味着不会为该特化生成任何（其他）定义。

## 25.3.3 特化顺序

如果一个特化的每个匹配其特化模式的实参列表也匹配另一个特化，但反之不成立，那么一个特化就比另一个更特化。例如：

```cpp
template<typename T>
class Vector;                    // general; the primary template
template<typename T>
class Vector<T*>;                // specialized for any pointer
template<>
class Vector<void*>;             // specialized for void*
```

每种类型都可以用作最一般 Vector 的模板实参，但只有指针可用于 Vector<T*>，只有 void* 可用于 Vector<void*>。

在对象、指针等的声明中，最特化的版本将优先于其他版本（§25.3）。

特化模式可以用由模板参数推导所允许的结构组合而成的类型来指定（§23.5.2）。

## 25.3.4 函数模板特化

特化对于模板函数也很有用（§25.2.5.1）。然而，我们可以重载函数，因此我们看到较少的特化。此外，C++ 仅支持函数的完全特化（§iso.14.7），因此我们在可能尝试偏特化的地方使用重载。

考虑 §12.5 和 §23.5 中的希尔排序。那些版本使用 < 比较元素，并使用详细代码交换元素。更好的定义将是：

```cpp
template<typename T>
bool less(T a, T b)
{
    return a < b;
}

template<typename T>
void sort(Vector<T>& v)
{
    const size_t n = v.size();

    for (int gap = n/2; 0 < gap; gap /= 2)
        for (int i = gap; i < n; ++i)
            for (int j = i-gap; 0 <= j; j -= gap)
                if (less(v[j+gap], v[j]))
                    swap(v[j], v[j+gap]);
}
```

这并没有改进算法本身，但它允许对其实现进行改进。我们现在有了 less 和 swap 作为命名实体，可以为它们提供改进的版本。这样的名称通常被称为定制点。

按所写，sort() 将无法正确排序 Vector<char*>，因为 < 将比较两个 char*。也就是说，它将比较每个字符串中第一个 char 的地址。相反，我们希望比较所指向的字符。对 const char* 的 less() 的简单特化将处理这一点：

```cpp
template<>
bool less<const char*>(const char* a, const char* b)
{
    return strcmp(a, b) < 0;
}
```

至于类（§25.3），template<> 前缀表示这是一个可以在没有模板参数的情况下指定的特化。模板函数名后的 <const char*> 意味着该特化将在模板实参为 const char* 的情况下使用。因为模板实参可以从函数实参列表推导出来，所以我们不需要显式指定它。因此，我们可以简化该特化的定义：

```cpp
template<>
bool less<>(const char* a, const char* b)
{
    return strcmp(a, b) < 0;
}
```

鉴于 template<> 前缀，第二个空的 <> 是冗余的，因此我们通常会简单地写：
