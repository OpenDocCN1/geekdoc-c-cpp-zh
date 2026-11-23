

此列表。这些的行为和工作方式与非智能指针转换函数 const_cast()、dynamic_cast()、static_cast() 和 reinterpret_cast() 类似，这些函数在第 11 章中有详细讨论。

## 引用计数的必要性

作为一般概念，引用计数是一种用于跟踪类或特定对象使用中实例数量的技术。引用计数智能指针是指跟踪有多少个智能指针被构建以引用单个实际指针或单个对象的智能指针。这样，智能指针可以避免双重删除。

双重删除问题很容易引发。请再次考虑本章前面介绍的 Simple 类，该类在对象创建和销毁时仅打印消息。如果你创建两个标准 shared_ptr 并让它们都引用同一个 Simple 对象，如下面的代码所示，当两个智能指针销毁时，它们都会尝试删除同一个对象：

```
void doubleDelete()
{
    Simple* mySimple = new Simple();
    shared_ptr<Simple> smartPtr1(mySimple);
    shared_ptr<Simple> smartPtr2(mySimple);
}
```

取决于你的编译器，这段代码可能会崩溃！如果你确实得到输出，可能如下所示：

```
Simple constructor called!
Simple destructor called!
Simple destructor called!
```

哎呀！构造函数调用一次，析构函数调用两次？unique_ptr 也会出现同样的问题。你可能会惊讶地发现，即使是引用计数的 shared_ptr 类也会这样表现。然而，根据 C++ 标准，这是正确的行为。你不应该像之前的 doubleDelete() 函数中那样使用 shared_ptr 来创建两个指向同一对象的 shared_ptr。相反，你应该像下面这样进行复制：

```
void noDoubleDelete()
{
    auto smartPtr1 = make_shared<Simple>();
    shared_ptr<Simple> smartPtr2(smartPtr1);
}
```

这是这段代码的输出：

```
Simple constructor called!
Simple destructor called!
```

尽管有两个 shared_ptr 指向同一个 Simple 对象，Simple 对象只被销毁一次。请记住，unique_ptr 不是引用计数的。事实上，unique_ptr 不允许你像在 noDoubleDelete() 函数中那样使用其拷贝构造函数。

如果你真的需要能够像之前 doubleDelete() 函数示例中所示那样编写代码，你将需要实现自己的智能指针来防止双重删除。但再次建议，使用标准 shared_ptr 模板来共享资源。只需避免像 doubleDelete() 函数中那样的代码，改用拷贝构造函数即可。

## 别名

shared_ptr 支持所谓的别名。这允许一个 shared_ptr 与另一个 shared_ptr 共享对指针（拥有的指针）的所有权，但指向不同的对象（存储的指针）。例如，可以用来让一个 shared_ptr 指向对象的成员，同时拥有该对象本身。下面是一个示例：

```
class Foo
{
public:
    Foo(int value) : mData(value) { }
    int mData;
};

auto foo = make_shared<Foo>(42);
auto aliasing = shared_ptr<int>(foo, &foo->mData);
```

只有当两个 shared_ptr（foo 和 aliasing）都被销毁时，Foo 对象才会被销毁。

拥有的指针用于引用计数，而当你解引用指针或在其上调用 get() 时，返回的是存储的指针。存储的指针用于大多数操作，例如比较运算符。你可以使用 owner_before() 方法，或 std::owner_less 类来基于拥有的指针进行比较。在某些情况下这很有用，例如将 shared_ptr 存储在 std::set 中。第 17 章详细讨论了 set 容器。

## weak_ptr

C++ 中还有一个与 shared_ptr 相关的类，称为 weak_ptr。weak_ptr 可以包含对由 shared_ptr 管理的资源的引用。weak_ptr 不拥有该资源，因此 shared_ptr 不会被阻止释放该资源。当 weak_ptr 被销毁时（例如当它超出作用域时），它不会销毁所指向的资源；然而，它可以用来确定该资源是否已由关联的 shared_ptr 释放。weak_ptr 的构造函数需要一个 shared_ptr 或另一个 weak_ptr 作为参数。要访问 weak_ptr 中存储的指针，你需要将其转换为 shared_ptr。有两种方法可以做到这一点：

- 对 weak_ptr 实例使用 lock() 方法，该方法返回一个 shared_ptr。如果与 weak_ptr 关联的 shared_ptr 在此期间已被释放，则返回的 shared_ptr 为 nullptr。
- 创建一个新的 shared_ptr 实例，并将 weak_ptr 作为参数传递给 shared_ptr 构造函数。如果与 weak_ptr 关联的 shared_ptr 已被释放，则会抛出 std::bad_weak_ptr 异常。

下面的示例演示了 weak_ptr 的用法：

```
void useResource(weak_ptr<Simple>& weakSimple)
{
    auto resource = weakSimple.lock();
    if (resource)
    {
        cout << "Resource still alive." << endl;
    } else {
        cout << "Resource has been freed!" << endl;
    }
}

int main()
{
    auto sharedSimple = make_shared<Simple>();
    weak_ptr<Simple> weakSimple(sharedSimple);

    // Try to use the weak_ptr.
    useResource(weakSimple);

    // Reset the shared_ptr.
    // Since there is only 1 shared_ptr to the Simple resource, this will
    // free the resource, even though there is still a weak_ptr alive.
    sharedSimple.reset();

    // Try to use the weak_ptr a second time.
    useResource(weakSimple);

    return 0;
}
```

这段代码的输出如下：

```
Simple constructor called!
Resource still alive.
Simple destructor called!
Resource has been freed!
```

从 C++17 开始，weak_ptr 也支持 C 风格数组，就像 shared_ptr 从 C++11 开始支持 C 风格数组一样。

## 移动语义

标准智能指针 shared_ptr、unique_ptr 和 weak_ptr 都支持移动语义，以使其高效。移动语义在第 9 章中有详细讨论；然而，目前细节并不重要。重要的是，这意味着从函数返回这样的智能指针非常高效。例如，你可以编写以下 create() 函数，并如在 main() 中所示使用它：

```
unique_ptr<Simple> create()
{
    auto ptr = make_unique<Simple>();
    // Do something with ptr...
    return ptr;
}
```

```
int main()
{
    unique_ptr<Simple> mySmartPtr1 = create();
    auto mySmartPtr2 = create();
    return 0;
}
```

## enable_shared_from_this

`std::enable_shared_from_this` 混入类允许对象上的方法安全地返回指向自身的 `shared_ptr` 或弱指针。混入类在第 28 章中有讨论。基本上，`enable_shared_from_this` 混入类向类添加以下两个方法：

- `shared_from_this()`：返回一个共享对象所有权的 `shared_ptr`。
- `weak_from_this()`：返回一个跟踪对象所有权的 `weak_ptr`。

这是一个高级特性，未作详细讨论，但以下代码简要演示了其用法：

```
class Foo : public enable_shared_from_this<Foo>
{
public:
    shared_ptr<Foo> getPointer() {
        return shared_from_this();
    }
};
```

```
int main()
{
    auto ptr1 = make_shared<Foo>();
    auto ptr2 = ptr1->getPointer();
}
```

请注意，只有当对象的指针已存储在 `shared_ptr` 中时，才能在该对象上使用 `shared_from_this()`。在示例中，`make_shared()` 在 `main()` 中用于创建名为 `ptr1` 的 `shared_ptr`，其中包含 `Foo` 的一个实例。在此 `shared_ptr` 创建后，可以在该 `Foo` 实例上调用 `shared_from_this()`。

以下是 `getPointer()` 方法的一个完全错误的实现：

```
class Foo
{
public:
    shared_ptr<Foo> getPointer() {
        return shared_ptr<Foo>(this);
    }
};
```

如果你使用与前面所示相同的 `main()` 代码，这种 `Foo` 实现会导致双重删除。你有两个完全独立的 `shared_ptr`（`ptr1` 和 `ptr2`）指向同一个对象，当它们超出作用域时，两者都会尝试删除该对象。

