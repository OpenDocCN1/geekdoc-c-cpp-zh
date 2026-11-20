

```
'std::vector<Tp, _Alloc>::~vector() [with _Tp = int, _Alloc = int]':
template_err.cc:6:   instantiated from here
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/../../../../include/c++/4.1.2/bits/stl_vector.h:272: error:
  'M_get_Tp_allocator' was not declared in this scope
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/../../../../include/c++/4.1.2/bits/stl_vector.h: In constructor
  'std::Vector_base<Tp, _Alloc>::Vector_base(const _Alloc&) [with _Tp = int,
  _Alloc = int]':
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/../../../../include/c++/4.1.2/bits/stl_vector.h:203:
  instantiated from here
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/../../../../include/c++/4.1.2/bits/stl_vector.h:107: error: no
  matching function for call to 'std::Vector_base<int, int>::_M_allocate()'
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/../../../../include/c++/4.1.2/bits/stl_vector.h:82: note:
  candidates are: std::_Vector_base<int, int>::_Vector_impl::_Vector_impl(const
  std::_Vector_base<int, int>::_Vector_impl&)
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/../../../../include/c++/4.1.2/bits/stl_vector.h: In member
  function 'void std::Vector_base<Tp, _Alloc>::_M_deallocate(_Tp*, size_t)'
  [with _Tp = int, _Alloc = int]':
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/../../../../include/c++/4.1.2/bits/stl_vector.h:119:
  instantiated from here
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/../../../../include/c++/4.1.2/bits/stl_vector.h:203:
  instantiated from here
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/../../../../include/c++/4.1.2/bits/stl_vector.h:133: error:
  'struct std::Vector_base<int, int>::_Vector_impl' has no member named
  'deallocate'
```

天底下到底发生了什么？谁是设计这个错误信息的魔鬼？问题在于：vector 有一个第二个参数是默认类型参数——通常编译器会自动提供它。但当你填写第二个参数时，它试图将 int 用作第二个模板参数，但这个参数不能是 int。编译器实际上在错误信息列表的开头附近就告诉了你这一点：

```
error: 'int' is not a class, struct, or union type
```

模板代码试图以整数无法使用的方式使用模板参数。例如，如果你有如下代码：

```
template <typename T>
class Foo
{
Foo ()
{
    T x;
    x.val = 1;
};
```

那么 T 不能是整数，因为 x（类型为 T）必须有一个名为 val 的字段，而整数根本没有字段，更不存在名为 val 的字段。

如果我们写

```
Foo<int> a;
```

代码将无法编译。

又是鸭子类型（参见第 326 页的“鸭子类型”）——模板不关心给定的确切类型，但它确实关心类型是否“适配”代码。在这里，整数不支持“x.val”语法，因此编译器拒绝它。

vector 模板对其第二个参数有类似的约束——它需要是一个支持比基本整数更多功能的类型。所有这些错误都在抱怨 int 作为该模板参数无效的许多不同方式！

面对这堵巨大的文本墙，和往常一样，最好从错误信息的开头开始，一次只修复一个错误。我将只提取直到看到单词“error”为止的文本。

```
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/.../.../.../include/c++/4.1.2/bits/stl_vector.h: In instantiation
of 'std::_Vector_base<int, int>':
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/.../.../.../include/c++/4.1.2/bits/stl_vector.h:159:
instantiated from 'std::vector<int, int>'
template_err.cc:6:   instantiated from here
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/.../.../.../include/c++/4.1.2/bits/stl_vector.h:78: error: 'int'
is not a class, struct, or union type
```

好吧，这样好多了，对吧？只有几行——几乎就像我们在前面关于鸭子类型的章节中看到的（参见第 326 页的“鸭子类型”）。我们可以处理这个！

让我们来看看这个更简单的错误信息。注意第一行说的是“正在实例化 std::Vector_base<int, int>。”模板实例化只是意味着“尝试用这一组模板参数编译模板”。这个错误表明使用这些参数创建模板时存在问题（Vector_base 是用于实现 vector 的辅助类）。下一行表明 Vector_base 模板编译失败，因为尝试创建模板 vector<int, int>，并且它告诉你这来自文件 template_err.cc 的第 6 行；template_err.cc 是我们的代码，所以现在我们知道导致问题的代码行了。

找到包含问题的代码行始终是弄清楚出了什么问题的第一步。你通常只需查看自己的代码就能看出问题所在。如果乍一看不明显，我们可以继续浏览实例化列表，直到看到实际的错误信息：error: 'int' is not a class, struct, or union type。这告诉你，编译器期望 int 是一个类或结构，而不是像 int 这样的内置类型。vector 应该能容纳任何类型，所以这表明传递给 vector 的模板参数有问题。此时，你应该再次检查如何声明 vector，你会发现只需要一个模板参数。

现在我们已经诊断出第一个问题，是时候修复它并重新编译了。通常你可以一次解决至少几个编译器错误，但对于模板来说，第一个错误往往会导致所有其他错误。最好一次只修复一个问题，避免为已经修复的错误抓头挠腮。

在这个例子中，超过一页的错误信息中，程序中的每一个错误都是由于添加了第二个 int 模板参数造成的。

## 自己测试一下

- 1. 什么时候应该使用模板？
- A. 当你想节省时间时
- B. 当你希望你的代码运行得更快时
- C. 当你需要用不同类型多次编写相同代码时
- D. 当你需要确保以后可以重用代码时

- 2. 什么时候需要为模板参数提供类型？
- A. 总是
- B. 仅在声明模板类实例时
- C. 仅当类型无法推断时
- D. 对于模板函数，仅当类型无法推断时；对于模板类，总是

- 3. 编译器如何判断模板参数是否可以与给定模板一起使用？
- A. 它实现了特定的 C++ 接口
- B. 你必须在声明模板时指定约束
- C. 它尝试使用模板参数；如果类型支持所有所需操作，它就接受它
- D. 你必须在声明模板时列出所有有效的模板类型

- 4. 将模板类放在头文件中与将普通类放在头文件中有何不同？
- A. 没有区别
- B. 普通类不能在头文件中定义任何方法
- C. 模板类必须在头文件中定义所有方法
- D. 模板类不需要相应的 .cpp 文件，但类需要

- 5. 什么时候应该将函数变成模板函数？
- A. 从一开始——你永远不知道什么时候需要为不同类型使用相同的逻辑，所以你应该始终制作模板方法
- B. 仅当你无法转换为函数当前要求的类型时
- C. 每当你刚刚为具有与第一个函数所用类型相似属性的不同类型编写了几乎相同的逻辑时
- D. 每当两个函数做“大约”相同的事情，并且你可以用几个额外的布尔参数调整逻辑时

- 6. 你什么时候会了解模板代码中的大多数错误？
- A. 一编译模板就知道
- B. 在链接阶段
- C. 运行程序时
- D. 当你第一次编译实例化模板的代码时

（解答见第 379 页）

## 练习题

- 1. 编写一个函数，接受一个 vector 并对其中的所有值求和，无论 vector 存储的是何种数值类型。
- 2. 修改第 24 章作为练习题实现的 vector 替换类，但将其改为模板，以便它可以存储任何类型。
- 3. 编写一个搜索方法，接受一个任意类型的 vector 和一个任意类型的值，如果该值在 vector 中则返回 true，否则返回 false。
- 4. 实现一个排序函数，接受一个任意类型的 vector，并按其自然排序顺序（使用 < 或 > 得到的顺序）对值进行排序。

