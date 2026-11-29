

![](img/12dcf0d57e9ed461434b4913ccb9487f_103_0.png)

## 图 5.3. 使用 shared_ptrs 和 weak_ptrs 的家庭

结果，程序现在有如下输出：

```
nico's family exists
- nico shared 1 times
- name of 1st kid of nicos mom: nico
delete nico
delete nico's dad
delete nico's mom
jim's family exists
delete jim
delete jim's dad
delete jim's mom
```

一旦我们失去对已创建家庭的句柄——无论是通过给 p 赋新值还是离开 main()——家庭中孩子对象就会失去其最后一个所有者（之前 use_count() 返回 1），这会导致父母双方都失去最后一个所有者。因此，最初由 new 创建的所有对象现在都被删除，以便调用它们的析构函数。

请注意，使用弱指针后，我们不得不稍微修改通过弱指针访问对象的方式。不再调用

```
p->mother->kids[0]->name
```

我们现在必须在表达式中插入 lock()

```
p->mother->kids[0].lock()->name
```

这会从 kids 向量中包含的 weak_ptr 得到一个 shared_ptr。如果无法进行此修改——例如，因为对象的最后一个所有者在此期间释放了对象——lock() 会返回一个空 shared_ptr。在这种情况下，调用 operator * 或 -> 会导致未定义行为。

如果不确定弱指针背后的对象是否仍然存在，你有几种选择：

- 1. 你可以调用 expired()，如果 weak_ptr 不再共享对象，则返回 true。此选项相当于检查 use_count() 是否等于 0，但可能更快。
- 2. 你可以使用相应的 shared_ptr 构造函数将 weak_ptr 显式转换为 shared_ptr。如果没有有效的引用对象，此构造函数将抛出 bad_weak_ptr 异常。这是一个派生自 std::exception 的类的异常，其中 what() 返回 "bad_weak_ptr"。有关所有标准异常的详细信息，请参见第 4.3.1 节，第 43 页。
- 3. 你可以调用 use_count() 来询问关联对象拥有的所有者数量。如果返回值为 0，则不再有有效对象。但是，请注意，你通常应该仅将 use_count() 用于调试目的；C++ 标准库明确指出："use_count() 不一定高效。"

例如：

```
try {
    shared_ptr<string> sp(new string("hi")); // create shared pointer
    weak_ptr<string> wp = sp; // create weak pointer out of it
    sp.reset(); // release object of shared pointer
    cout << wp.use_count() << endl; // prints: 0
    cout << boolalpha << wp.expired() << endl; // prints: true
    shared_ptr<string> p(wp); // throws std::bad_weak_ptr
}
catch (const std::exception& e) {
    cerr << "exception: " << e.what() << endl; // prints: bad_weak_ptr
}
```

## 5.2.3 滥用共享指针

尽管 shared_ptr 提高了程序安全性，因为与对象关联的资源通常会自动释放，但当对象不再使用时，仍可能出现问题。刚才讨论的一个问题是由循环依赖引起的"悬空指针"。

作为另一个问题，你必须确保只有一组 shared_ptr 拥有对象。

以下代码无法工作：

9 对于异常，what() 的返回值通常是特定于实现的。但是，标准规定这里应返回 "bad_weak_ptr"。尽管如此，实现可能不遵循此建议；例如，GCC 4.6.1 返回了 "std::bad_weak_ptr"。

```
int* p = new int;
shared_ptr<int> sp1(p);
shared_ptr<int> sp2(p); // ERROR: two shared pointers manage allocated int
```

问题在于，当 sp1 和 sp2 都失去对 p 的所有权时，它们都会释放关联资源（调用 delete）。一般来说，拥有两个所有者组意味着，每当每个组的最后一个所有者失去所有权或被销毁时，关联资源的释放都会执行两次。因此，你应该在创建带有关联资源的对象时立即直接初始化智能指针：

```
shared_ptr<int> sp1(new int);
shared_ptr<int> sp2(sp1); // OK
```

此问题也可能间接发生。在刚才介绍的示例中，假设我们想为 Person 引入一个成员函数，它既创建从孩子到父母的引用，也创建相应的反向引用：

```
shared_ptr<Person> mom(new Person(name+"'s mom"));
shared_ptr<Person> dad(new Person(name+"'s dad"));
shared_ptr<Person> kid(new Person(name));
kid->setParentsAndTheirKids(mom, dad);
```

以下是 setParentsAndTheirKids() 的天真实现：

```
class Person {
public:
...
void setParentsAndTheirKids (shared_ptr<Person> m = nullptr,
shared_ptr<Person> f = nullptr) {
mother = m;
father = f;
if (m != nullptr) {
m->kids.push_back(shared_ptr<Person>(this)); // ERROR
}
if (f != nullptr) {
f->kids.push_back(shared_ptr<Person>(this)); // ERROR
}
}
...
```

问题在于从 this 创建 shared_ptr。我们这样做是因为我们想设置成员 mother 和 father 的 kids。但要做到这一点，我们需要一个指向孩子的 shared_ptr，而我们手头没有。但是，从 this 创建一个新的 shared_ptr 并不能解决问题，因为我们随后打开了一个新的所有者组。

解决此问题的一种方法是将指向孩子的 shared_ptr 作为第三个参数传递。

但是 C++ 标准库提供了另一种选择：类 std::enable_shared_from_this<...>。你可以使用类 std::enable_shared_from_this<> 来派生你的类，该类表示由 shared_ptr 管理的对象，并将你的类名作为模板参数传递。这样做允许你使用派生成员函数 shared_from_this() 从 this 创建正确的 shared_ptr：

```
class Person : public std::enable_shared_from_this<Person> {
public:
...
void setParentsAndTheirKids (shared_ptr<Person> m = nullptr,
shared_ptr<Person> f = nullptr) {
mother = m;
father = f;
if (m != nullptr) {
m->kids.push_back(shared_from_this()); // OK
}
if (f != nullptr) {
f->kids.push_back(shared_from_this()); // OK
}
}; ...
};
```

完整的生成程序位于 util/enableshared1.cpp 中。

请注意，你不能在构造函数中调用 shared_from_this()（当然，你可以调用，但结果是运行时错误）：

```
class Person : public std::enable_shared_from_this<Person> {
public:
...
Person (const string& n,
shared_ptr<Person> m = nullptr,
shared_ptr<Person> f = nullptr)
: name(n), mother(m), father(f) {
if (m != nullptr) {
m->kids.push_back(shared_from_this()); // ERROR
}
if (f != nullptr) {
f->kids.push_back(shared_from_this()); // ERROR
}
} ...
};
```

问题在于，shared_ptr 在 Person 构造结束时将其自身存储在 Person 基类 enable_shared_from_this<> 的私有成员中。

因此，在初始化 shared_ptr 的对象构造期间，绝对无法创建 shared_ptr 的循环引用。你必须分两步来做——无论如何都要这样做。

## 5.2.4 共享指针和弱指针详解

让我们总结并展示 shared 和 weak 指针提供的完整接口。

### shared_ptr 类详解

如第 5.2.1 节（第 76 页）所介绍，类 shared_ptr 提供了具有共享所有权语义的智能指针概念。每当 shared_ptr 的最后一个所有者被销毁时，关联对象就会被删除（或关联资源被清理）。

类 shared_ptr<> 是为初始指针引用的对象类型实现的：

```
namespace std {
 template <typename T>  
 class shared_ptr  
 {
 public:  
 typedef T element_type;  
 ...  
};
}
```

元素类型可能是 void，这意味着 shared_ptr 共享一个具有未指定类型的对象的所有权，就像 void* 一样。

空 shared_ptr 不共享对象的所有权，因此 use_count() 返回 0。但是，请注意，由于一个特殊的构造函数，shared_ptr 仍然可能引用一个对象。

表 5.3 和 5.4 列出了 shared_ptr 提供的所有操作。

每当所有权转移给已经拥有另一个对象的 shared_ptr 时，如果该 shared_ptr 是之前拥有的对象的最后一个所有者，则会调用该对象的删除器。如果 shared_ptr 通过赋予新值或调用 reset() 获得新值，也适用同样的情况：如果 shared_ptr 之前拥有一个对象并且是最后一个所有者，则会为该对象调用相应的删除器（或 delete()）。请再次注意，传递的删除器不得抛出异常。

shared_ptr 可以使用不同的对象类型，前提是存在隐式指针转换。因此，构造函数、赋值运算符和 reset() 是成员模板，而比较运算符则针对不同类型进行模板化。

所有比较运算符都比较 shared_ptr 内部使用的原始指针（即，它们对 get() 返回的值调用相同的运算符）。它们都有以 nullptr 作为参数的重载。因此，你可以检查是否存在有效指针，甚至可以检查原始指针是否小于或大于 nullptr。

接受 weak_ptr 参数的构造函数，如果弱指针为空（expired() 返回 true），则抛出 bad_weak_ptr（参见第 5.2.2 节，第 89 页）。

