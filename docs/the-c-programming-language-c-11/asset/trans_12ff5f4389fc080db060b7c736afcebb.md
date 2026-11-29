

### 23.4.6.3 嵌套的使用

一般来说，尽量保持信息尽可能局部是个好主意。这样一来，名称更容易找到，也不太可能干扰程序中的其他内容。这种思路导致将类型定义为成员。这样做通常是个好主意。然而，对于类模板的成员，我们必须考虑参数化是否适用于成员类型。从形式上讲，模板的成员依赖于模板的所有参数。在成员的行为实际上并未使用每个模板参数的情况下，这可能会带来不幸的副作用。一个著名的例子是链表的链接类型。请考虑：

```
template<typename T, typename Allocator>
class List {
private:
    struct Link {
        T val;
        Link* succ;
        Link* prev;
    };
    // ...
};
```

这里，Link 是 List 的实现细节。因此，它似乎是在 List 作用域内定义甚至保持私有的类型的完美示例。这是一种流行的设计，通常工作得很好。但令人惊讶的是，与使用非本地 Link 类型相比，这可能会带来性能开销。假设 Link 的没有任何成员依赖于 Allocator 参数，并且我们需要 List<double,My_allocator> 和 List<double,Your_allocator>。现在 List<double,My_allocator>::Link 和 List<double,Your_allocator>::Link 是不同的类型，因此使用它们的代码不能（没有聪明的优化器）相同。也就是说，当 Link 只使用 List 的两个模板参数中的一个时，将其设为成员意味着会产生一些代码膨胀。这引导我们考虑一种 Link 不是成员的设计：

```
template<typename T, typename Allocator>
class List {
```

```
template<typename T>
class Link {
    template<typename U, typename A>
    friend class List;
    T val;
    Link* succ;
    Link* prev;
};
```

```
template<typename T, typename Allocator>
class List {
    // ...
};
```

我将 Link 的所有成员设为私有，并授予 List 访问权限。除了使 Link 名称非本地化之外，这保留了 Link 是 List 实现细节的设计意图。

但是，如果嵌套类不被视为实现细节呢？也就是说，如果我们需要一个面向多种用户的关联类型呢？请考虑：

```
template<typename T, typename A>
class List {
public:
    class Link {
    public:
        // ... useful iterator operations ...
    };
    Iterator<T,A> begin();
    Iterator<T,A> end();
    // ...
};
```

这里，成员类型 List<T,A>::iterator（显然）不使用第二个模板参数 A。然而，因为 iterator 是成员，因此从形式上依赖于 A（编译器不知道相反的情况），我们无法编写一个函数来处理 List，而不考虑它们是如何使用分配器构造的：

```
void fct(List<int>::iterator b, List<int>::iterator e) // error: List takes two arguments
{
    auto p = find(b,e,17);
    // ...
}
```

```
void user(List<int,My_allocator>& lm, List<int,Your_allocator>& ly)
{
    fct(lm.begin(),lm.end());
    fct(ly.begin(),ly.end());
}
```

相反，我们需要编写一个依赖于分配器参数的函数模板：

```
void fct(List<int,My_allocator>::iterator b, List<int,My_allocator>::iterator e)
{
    auto p = find(b,e,17);
    // ...
}
```

然而，这破坏了我们的用户：

```
void user(List<int,My_allocator>& lm, List<int,Your_allocator>& ly)
{
    fct(lm.begin(),lm.end());
    fct(ly.begin(),ly.end());    // error: fct takes List<int,My_allocator>::iterators
}
```

我们可以将 fct 设为模板，并为每个分配器生成单独的特化。然而，这会为每次使用 Iterator 生成一个新的特化，因此可能导致显著的代码膨胀 [Tasfi:2009]。同样，我们通过将 Iterator 移出类模板来解决这个问题：

```
template<typename T>
struct Iterator {
    Link<T>* current_position;
};
```

```
template<typename T, typename A>
class List {
public:
    Iterator<T> begin();
    Iterator<T> end();
    // ...
};
```

这使得具有相同第一个模板参数的每个 List 的迭代器在类型上可以互换。在这种情况下，这正是我们想要的。我们的 user() 现在按定义工作。如果 fct() 被定义为函数模板，那么 fct() 的定义只会有一个副本（实例化）。我的经验法则是“除非类型真正依赖于每个模板参数，否则避免在模板中使用嵌套类型。” 这是避免代码中不必要依赖的一般规则的一个特例。

### 23.4.7 友元

如 §23.4.6.3 所示，模板类可以将函数指定为友元。请考虑 §19.4 中的 Matrix 和 Vector 示例。通常，Matrix 和 Vector 都将是模板：

```
template<typename T> class Matrix;
template<typename T>
class Vector {
    T v[4];
public:
    friend Vector operator*<>(const Matrix<T>&, const Vector&);
    // ...
};
```

```
template<typename T>
class Matrix {
    Vector<T> v[4];
public:
    friend Vector<T> operator*<>(const Matrix&, const Vector<T>&);
    // ...
};
```

友元函数名称后面的 <> 是为了明确该友元是一个模板函数。如果没有 <>，将假设是一个非模板函数。然后可以定义乘法运算符以直接访问 Vector 和 Matrix 的数据：

```
template<typename T>
Vector<T> operator*(const Matrix<T>& m, const Vector<T>& v)
{
    Vector<T>& r;
    // ... use m[v][i] and v[v][i] for direct access to elements ...
    return r;
}
```

友元不影响定义模板类的作用域，也不影响使用模板的作用域。相反，友元函数和运算符是根据其参数类型查找的（§14.2.4, §18.2.5, iso.11.3）。与成员函数一样，友元函数仅在使用时才会实例化（§26.2.1）。

与其他类一样，类模板可以将其他类指定为友元。例如：

```
class C;
using C2 = C;

template<typename T>
class My_class {
    friend C;          // OK: C is a class
    friend C2;         // OK: C2 is an alias for a class
    friend C3;         // error: no class C3 in scope
    friend class C4;   // OK: introduces a new class C4
};
```

自然，有趣的情况是友元依赖于模板参数的情况。例如：

```
template<typename T>
class my_other_class {
    friend T;          // my argument is my friend!
    friend My_class<T>;  // My_class with the corresponding argument is my friend
    friend class T;    // error: redundant 'class'
};
```

一如既往，友元关系既不继承也不传递（§19.4）。例如，即使 My_class<int> 是友元且 C 是 My_class<int> 的友元，C 也未成为 My_other_class<int> 的友元。

我们不能直接将模板设为类的友元，但可以将友元声明设为模板。例如：

```
template<typename T, typename A>
class List;

template<typename T>
class Link {
    template<typename U, typename A>
    friend class List;
    // ...
};
```

不幸的是，无法表达 Link<X> 应仅作为 List<X> 的友元。

友元类旨在允许表示紧密相关概念的小簇。复杂的友元模式几乎肯定是设计错误。

## 23.5 函数模板

对许多人来说，模板的第一个也是最明显的用途是定义和使用容器类，例如 `vector`（§31.4）、`list`（§31.4.2）和 `map`（§31.4.3）。不久之后，就需要函数模板来操作此类容器。对 `vector` 进行排序是一个简单的示例：

```
template<typename T> void sort(vector<T>&);    // declaration

void f(vector<int>& vi, vector<string>& vs)
{
    sort(vi);    // sort(vector<int>&);
    sort(vs);    // sort(vector<string>&);
}
```

调用函数模板时，函数参数的类型决定使用哪个版本的模板；也就是说，模板参数从函数参数中推导（§23.5.2）。

自然，函数模板必须在某处定义（§23.7）：

```
template<typename T>
void sort(vector<T>& v)        // definition
    // Shell sort (Knuth, Vol. 3, pg. 84)
{
    const size_t n = v.size();

    for (int gap=n/2; 0<gap; gap/=2)
        for (int i=gap; i<n; ++i)
            for (int j=i-gap; 0<=j; j-=gap)
                if (v[j+gap]<v[j]) {    // swap v[j] and v[j+gap]
                    T temp = v[j];
                    v[j] = v[j+gap];
                    v[j+gap] = temp;
                }
}
```

请将此定义与 §12.5 中定义的 `sort()` 进行比较。这个模板化版本更简洁、更短，因为它可以依赖更多关于其排序的元素类型的信息。通常，它也更快，因为它不依赖于用于比较的函数指针。这意味着不需要间接函数调用，并且对简单的 `<` 进行内联很容易。

进一步简化是使用标准库模板 `swap()`（§35.5.2）将操作简化为其自然形式：

```
if (v[j+gap]<v[j])
    swap(v[j],v[j+gap]);
```

