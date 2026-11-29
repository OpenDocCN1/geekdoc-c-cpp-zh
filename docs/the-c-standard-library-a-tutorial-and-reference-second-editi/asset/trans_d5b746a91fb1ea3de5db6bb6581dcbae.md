
接受指针和删除器作为参数的构造函数针对不同类型进行了重载，因此指定了以下行为：

```
D d;
unique_ptr<int, D> p1(new int, D()); // instance of the deleter type
unique_ptr<int, D> p2(new int, d); // D must be MoveConstructible
unique_ptr<int, D&> p3(new int, d); // D must be CopyConstructible
unique_ptr<int, const D&> p4(new int, D()); // Error: rvalue deleter object
// cannot have reference deleter type
```

对于单个对象，移动构造函数和赋值运算符是成员模板，因此可以进行类型转换。所有比较运算符都针对不同的元素类型和删除器类型进行了模板化。

所有比较运算符都比较共享指针内部使用的原始指针（对 get() 返回的值调用相同的运算符）。它们都有以 nullptr 作为参数的重载。因此，你可以检查是否存在有效指针，甚至可以检查原始指针是小于还是大于 nullptr。

与单对象接口相比，数组类型的特化有以下差异：

- 而不是运算符 * 和 ->，提供了运算符 []。
- 默认删除器调用 delete[] 而不是仅 delete。
- 不支持不同类型之间的转换。特别是不支持指向派生元素类型的指针。

请注意，删除器接口与类 shared_ptr 不同（详情见第 5.2.1 节，第 80 页）。但是，与共享指针一样，删除器不得抛出异常。

## 5.2.7 类 auto_ptr

与 C++11 不同，C++98 标准库只提供了一种智能指针类 auto_ptr，自 C++11 起已弃用。其目标是提供 unique_ptr 现在所具有的语义。但是，类 auto_ptr 引入了一些问题：

- 在设计之初，语言对构造函数和赋值运算符没有移动语义。然而，目标仍然是提供所有权转移的语义。结果，复制和赋值运算符获得了移动语义，这可能会造成严重问题，尤其是在将 auto_ptr 作为参数传递时。
- 没有删除器的语义，因此只能用它来处理用 new 分配的单个对象。
- 由于这最初是 C++ 标准库提供的唯一智能指针，因此它经常被滥用，尤其是假设它提供了像类 shared_ptr 现在那样的共享所有权语义。

关于意外丢失所有权的危险，请考虑以下示例，它由一个打印 auto_ptr 所引用对象的天真函数实现组成：

```
// this is a bad example
template <typename T>
void bad_print(std::auto_ptr<T> p) // p gets ownership of passed argument
{
    // does p own an object ?
    if (p.get() == NULL) {
        std::cout << "NULL";
    } else {
        std::cout << *p;
    } // Oops, exiting deletes the object to which p refers
}
```

每当将 auto_ptr 传递给 bad_print() 的此实现时，它拥有的对象（如果有）都会被删除。原因是作为参数传递的 auto_ptr 的所有权被传递给了参数 p，而 p 在函数退出时删除它拥有的对象。这可能不是程序员的意图，并会导致致命的运行时错误。

```
std::auto_ptr<int> p(new int);
* p = 42; // change value to which p refers
bad_print(p); // Oops, deletes the memory to which p refers
* p = 18; // RUNTIME ERROR
```

这种行为在将 auto_ptr 传递给容器时尤其适用。使用 unique_ptr 时，这种错误不再可能，因为你必须显式地使用 std::move() 传递参数。

## 5.2.8 关于智能指针的最后说明

正如我们所见，C++11 提供了两种智能指针概念：

- 1. shared_ptr 用于共享所有权
- 2. unique_ptr 用于独占所有权

后者取代了 C++98 中现已弃用的旧 auto_ptr。

### 性能问题

你可能会好奇，为什么 C++ 标准库不仅提供一个具有共享所有权语义的智能指针类，因为这也可以避免资源泄漏或转移所有权。答案与共享指针的性能影响有关。

类 shared_ptr 采用非侵入式（noninvasive）方法实现，这意味着该类管理的对象不必满足特定要求，例如共同基类。最大的优势是，该概念可以应用于任何类型，包括基本数据类型。代价是 shared_ptr 对象在内部需要多个成员：指向被引用对象的普通指针，以及所有引用同一对象的共享指针共享的引用计数。因为弱指针可能引用共享对象，你甚至需要另一个计数器。（即使不再有共享指针使用某个对象，你也需要该计数器，直到所有弱指针都不再引用它为止，否则，你无法保证它们返回 use_count() 为 0。）18

因此，共享指针和弱指针在内部需要额外的辅助对象，内部指针指向这些对象，这意味着某些特定优化不可能（包括空基类优化，该优化可以消除任何内存开销）。

独占指针不需要任何这种开销。它们的“智能”基于特殊构造函数和特殊析构函数以及消除复制语义。使用无状态或空删除器时，独占指针应消耗与原生指针相同的内存量，并且与使用原生指针并手动执行删除相比，不应有运行时开销。但是，为了避免引入不必要的开销，你应该为删除器使用函数对象（包括 lambda），以便在理想情况下实现零开销的最佳优化。

### 使用问题

智能指针并不完美，你仍然需要知道它们解决哪些问题以及哪些问题仍然存在。例如，对于任何智能指针类，你都不应该从同一个原始指针创建多个智能指针。

有关在多个 STL 容器中使用共享指针的示例，请参见第 7.11 节，第 388 页。类 shared_ptr 和 unique_ptr 提供了处理数组和删除器的不同方法。类 unique_ptr 为数组提供了偏特化，该特化提供了不同的接口。它更灵活，并带来一些性能开销，但使用它可能需要多花一点工夫。

最后，请注意，一般来说，智能指针不是线程安全的，尽管某些保证适用。有关详细信息，请参见第 5.2.4 节，第 96 页。

18 感谢 Howard Hinnant 指出这一点。

## 5.3 数值限制

数值类型通常具有平台相关的限制。C++ 标准库在模板 numeric_limits 中提供了这些限制。这些数值限制取代并补充了普通预处理器 C 常量，这些常量对于整数类型仍可在 <climits> 和 <climits.h> 中使用，对于浮点类型则可在 <cfloat> 和 <float.h> 中使用。数值限制的新概念有两个优势：首先，它提供了更多的类型安全性。其次，它使程序员能够编写评估这些限制的模板。

数值限制将在本节余下部分讨论。但是，请注意，始终最好通过使用类型的最小保证精度来编写平台无关的代码。这些最小值在表 5.8 中提供。

| 类型 | 最小大小 |
|------|----------|
| char | 1 字节（8 位） |
| short int | 2 字节 |
| int | 2 字节 |
| long int | 4 字节 |
| long long int | 8 字节 |
| float | 4 字节 |
| double | 8 字节 |
| long double | 8 字节 |

表 5.8. 内置类型的最小大小

### 类 numeric_limits<>

你通常使用模板为任何类型一次性实现某些内容。但是，你也可以使用模板提供一个通用接口，该接口针对每个类型（在有用时）实现。你可以通过提供通用模板的特化来做到这一点。这种技术的典型示例是 numeric_limits，其工作原理如下：

- 通用模板为任何类型提供默认数值：

```
namespace std {
// general numeric limits as default for any type
template <typename T>
class numeric_limits {
public:
// by default no specialization for any type T exists
static constexpr bool is_specialized = false;
}
```

19 请注意，“字节”指 8 位的八位字节。严格来说，即使是 long int 也可能具有一个至少 32 位的字节。
