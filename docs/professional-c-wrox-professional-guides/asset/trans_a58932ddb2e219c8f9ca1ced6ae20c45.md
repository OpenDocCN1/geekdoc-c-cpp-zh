

同样，你可以使用 *输入流迭代器*，`istream_iterator`，通过迭代器抽象从输入流中读取值。元素使用 `operator>>` 读取。`istream_iterator` 可以作为算法和容器方法中的源。其使用不如 `ostream_iterator` 常见，因此我们在此不展示示例。

## 插入迭代器

如第13章所述，诸如 `copy()` 之类的算法不会将元素插入容器中；它们只是用新元素替换范围中的旧元素。为了使诸如 `copy()` 之类的算法更加有用，STL 提供了三种 *插入迭代器适配器*，它们实际上将元素插入容器中。它们以容器类型为模板，并在其构造函数中获取实际的容器引用。通过提供必要的迭代器接口，这些适配器可以用作诸如 `copy()` 之类算法的目标迭代器。然而，它们不是替换容器中的元素，而是对其容器进行调用以实际插入新元素。

基本的 `insert_iterator` 在容器上调用 `insert(position, element)`，`back_insert_iterator` 调用 `push_back(element)`，而 `front_insert_iterator` 调用 `push_front(element)`。

例如，你可以将 `back_insert_iterator` 与 `remove_copy_if()` 算法一起使用，将 `vectorOne` 中所有不等于 100 的元素填充到 `vectorTwo` 中：

![](img/54b594caaf7430c479dc1b5dd490a4e6_630_0.png)

```cpp
// The implementation of populate_container() is identical to that shown in
// Chapter 13, so it is omitted here.
vector<int> vectorOne, vectorTwo;
populate_container(vectorOne);

// insert elements into vectorTwo:
back_insert_iterator<vector<int>> inserter(vectorTwo);
remove_copy_if(vectorOne.begin(), vectorOne.end(), inserter,
               [](int i) { return i == 100; });
copy(vectorTwo.begin(), vectorTwo.end(), ostream_iterator<int>(cout, " "));
```

代码片段来自 IteratorAdapters\BackInsertIterator.cpp

如你所见，当你使用插入迭代器时，无需预先设置目标容器的大小。

你也可以使用 `back_inserter()` 实用函数来创建 `back_insert_iterator`。例如，在前一个示例中，你可以删除定义 `inserter` 变量的行，并按如下方式重写 `remove_copy_if()` 调用。结果与前一个实现完全相同：

```cpp
remove_copy_if(vectorOne.begin(), vectorOne.end(),
               back_inserter(vectorTwo), [](int i) { return i == 100; });
```

`insert_iterator` 和 `front_insert_iterator` 的工作方式类似，区别在于 `insert_iterator` 还在其构造函数中接受一个初始迭代器位置，并将其传递给第一次 `insert(position, element)` 调用。后续的迭代器位置提示是根据每次 `insert()` 调用的返回值生成的。

insert_iterator 的一大好处是，它允许你将关联容器用作修改算法的目标。第13章解释了关联容器的问题在于，你不允许修改正在迭代的元素。通过使用 insert_iterator，你可以将元素插入其中，从而使容器能够在内部正确地对它们进行排序。关联容器实际上支持一种接受迭代器位置的 insert() 形式，并且应该将该位置用作“提示”，它们可以忽略该提示。当你在关联容器上使用 insert_iterator 时，可以传递容器的 begin() 或 end() 迭代器作为提示。以下是前一个示例的修改版本，其中目标容器是 set 而不是 vector：

```cpp
// The implementation of populateContainer() is identical to that shown in
// Chapter 13, so it is omitted here.
vector<int> vectorOne;
set<int> setOne;
populateContainer(vectorOne);
insert_iterator<set<int> > inserter(setOne, setOne.begin());
remove_copy_if(vectorOne.begin(), vectorOne.end(), inserter,
[](int i){return i%100;});
copy(setOne.begin(), setOne.end(), ostream_iterator<int>(cout, " "));
```

代码片段来自 IteratorAdapters/InsertIterator.cpp

请注意，insert_iterator 在每次调用 insert() 后都会修改其传递给 insert() 的位置提示，使得该位置位于刚插入元素之后的一个位置。

## C++11 移动迭代器

第9章讨论了一种名为移动语义的新 C++11 特性，可用于在你知道源对象在赋值或拷贝构造后将被销毁的情况下防止不必要的拷贝。C++11 还引入了 move_iterator。move_iterator 的解引用运算符会自动将值转换为右值引用，这意味着该值可以在没有拷贝开销的情况下移动到新目标。在使用移动语义之前，你需要确保你的对象支持它。以下 MoveableClass 支持移动语义。有关详细信息，请参见第9章。

```cpp
class MoveableClass
{
public:
	MoveableClass() {
		cout << "Default constructor" << endl;
	}
	MoveableClass(const MoveableClass& src) {
		cout << "Copy constructor" << endl;
	}
	MoveableClass(MoveableClass&& src) {
		cout << "Move constructor" << endl;
	}
	MoveableClass& operator=(const MoveableClass& rhs) {
		cout << "Copy assignment operator" << endl;
		return *this;
	}
}
```

```cpp
MoveableClass& operator=(MoveableClass&& rhs) {
    cout << "Move assignment operator" << endl;
    return *this;
}
```

代码片段来自 IteratorAdapters/MoveIterators.cpp

此处的构造函数和赋值运算符并没有做任何有用的事情，只是打印一条消息，以便轻松查看正在调用哪一个。现在你有了这个类，可以按如下方式定义一个 vector 并在其中存储几个 MoveableClass 实例：

![](img/54b594caaf7430c479dc1b5dd490a4e6_632_0.png)

```cpp
vector<MoveableClass> vecSource;
MoveableClass mc;
vecSource.push_back(mc);
vecSource.push_back(mc);
```

代码片段来自 IteratorAdapters/MoveIterators.cpp

第二行代码使用默认构造函数创建一个 MoveableClass 实例。第一次 push_back() 调用触发拷贝构造函数，将 mc 拷贝到 vector 中。此操作后，vector 将有空间容纳一个元素，即 mc 的第一个副本。

第二次 push_back() 调用触发 vector 调整自身大小，以分配第二个元素的空间。这种调整会导致调用移动构造函数，将旧 vector 中的每个元素移动到新的调整大小后的 vector。之后，拷贝构造函数被触发，将 mc 第二次拷贝到 vector 中。输出应如下所示：

```
Default constructor
Copy constructor
Move constructor
Copy constructor
```

你可以按如下方式创建一个名为 vecOne 的新 vector，其中包含 vecSource 中元素的副本：

```cpp
vector<MoveableClass> vecOne(vecSource.begin(), vecSource.end());
```

不使用 move_iterators，此代码会触发两次拷贝构造函数，每个 vecSource 中的元素一次：

```
Copy constructor
Copy constructor
```

通过使用 make_move_iterator() 函数创建 move_iterators，将调用 MoveableClass 的移动构造函数，而不是拷贝构造函数：

```cpp
vector<MoveableClass> vecTwo(make_move_iterator(vecSource.begin()),
                             make_move_iterator(vecSource.end()));
```

这将生成以下输出：

```
Move constructor
Move constructor
```

> 一旦对象被移动，你就不应再访问原始对象。例如，在前一个示例中，将对象移动到 vecTwo 后，不应再访问 vecSource 中的对象。有关移动语义的详细信息，请参见第9章。

## 扩展 STL

STL 包含许多可用于你的应用程序的有用容器、算法和迭代器。然而，任何库都不可能包含所有潜在客户端可能需要的所有实用工具。因此，最好的库是可扩展的：它们允许客户端调整和添加基本功能，以获得所需的精确功能。STL 由于其将数据与操作数据的算法分离的基本结构，天生就是可扩展的。你可以通过提供符合 STL 标准的迭代器来编写自己的容器，使其能够与 STL 算法一起工作。同样，你可以编写一个与标准容器的迭代器一起工作的函数。本节解释了扩展 STL 的规则，并提供扩展的示例实现。

### 为什么要扩展 STL？

如果你坐下来在 C++ 中编写算法或容器，你可以选择遵循 STL 约定，也可以不遵循。对于简单的容器和算法，遵循 STL 指南可能不值得额外的努力。然而，对于你打算重用的大量代码，这种努力是有回报的。首先，其他 C++ 程序员会更容易理解代码，因为你遵循了既定的接口指南。其次，你可以在 STL 的其他部分（算法或容器）中使用你的容器或算法，而无需提供特殊的技巧或适配器。最后，这将迫使你采用开发健壮代码所需的必要严谨性。

### 编写 STL 算法

第13章描述了一组作为 STL 一部分的有用算法，但你不可避免地会在程序中遇到需要新算法的情况。发生这种情况时，编写自己的算法通常并不困难，该算法可以像标准算法一样与 STL 迭代器一起工作。

### find_all()

假设你想在给定范围内查找所有匹配谓词的元素。find() 和 find_if() 算法是最可能的候选算法，但每个都返回一个迭代器

