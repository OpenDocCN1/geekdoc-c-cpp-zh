

## 错误处理的常见问题

是否在程序中使用异常，由你和你的同事决定。但是，无论是否使用异常，都强烈建议为你的程序制定正式的错误处理计划。如果使用异常，通常更容易制定统一的错误处理方案，但不用异常也并非不可能。良好计划最重要的方面是程序所有模块中错误处理的统一性。确保项目中的每个程序员都理解并遵循错误处理规则。

本节在异常的上下文中讨论最常见的错误处理问题，但这些问题也与不使用异常的程序相关。

## 内存分配错误

尽管本书到目前为止的所有示例都忽略了这种可能性，但内存分配可能会失败。在当前的64位平台上，这几乎永远不会发生，但在移动设备或旧系统上，内存分配可能会失败。在这样的系统上，你必须考虑内存分配失败的情况。C++提供了几种不同的方法来处理内存错误。

`new`和`new[]`的默认行为是，如果无法分配内存，则抛出类型为`bad_alloc`的异常（定义在`<new>`头文件中）。你的代码可以捕获这些异常并适当处理。

将所有对`new`和`new[]`的调用都用`try/catch`包装是不现实的，但至少在尝试分配大块内存时应该这样做。以下示例演示如何捕获内存分配异常：

```cpp
int* ptr = nullptr;
size_t integerCount = numeric_limits<size_t>::max();
try {
    ptr = new int [integerCount];
} catch (const bad_alloc& e) {
    cerr << "FILE: " << __FILE__ << "\n"
         << "Unable to allocate memory: " << e.what() << endl;
    // Handle memory allocation failure.
    return;
}
// Proceed with function that assumes memory has been allocated.
```

请注意，此代码使用了预定义的预处理器符号`__FILE__`和`__LINE__`，它们将被替换为文件名和当前行号。这使得调试更加容易。

> **注意** 此示例将错误消息打印到`cerr`。这假设你的程序在控制台中运行。在GUI应用程序中，你通常没有控制台，在这种情况下，你需要以GUI特定的方式向用户显示错误。

当然，如果这对你的程序有效，你可以在程序的更高位置使用单个try/catch块来批量处理许多可能的new失败。

另一个需要考虑的点是，记录错误可能会尝试分配内存。如果new失败，甚至可能没有足够的内存来记录错误消息。

### 不抛出异常的new

如果你不喜欢异常，可以回归到旧的C模型，即内存分配例程在无法分配内存时返回空指针。C++提供了new和new[]的nothrow版本，如果分配内存失败，它们返回nullptr而不是抛出异常。这是通过使用new(nothrow)语法而不是new来完成的，如以下示例所示：

```cpp
int* ptr = new(nothrow) int[integerCount];
if (ptr == nullptr) {
    cerr << "FILE: " << __FILE__ << " LINE: " << __LINE__
         << ": Unable to allocate memory!" << endl;
    // Handle memory allocation failure.
    return;
}
// Proceed with function that assumes memory has been allocated.
```

语法有点奇怪：你确实像把"nothrow"作为new的参数来写（它确实是）。

### 自定义内存分配失败行为

C++允许你指定一个new处理器回调函数。默认情况下，没有new处理器，因此new和new[]只是抛出bad_alloc异常。但是，如果存在new处理器，内存分配例程在内存分配失败时会调用new处理器，而不是抛出异常。如果new处理器返回，内存分配例程会尝试再次分配内存，如果失败则再次调用new处理器。除非你的new处理器通过三种替代方案之一改变情况，否则这个循环可能会变成无限循环。实际上，有些选项比其他选项更好。以下是评论列表：

- 释放更多内存。暴露空间的一个技巧是在程序启动时分配一大块内存，然后在new处理器中释放它。一个实际示例是当你遇到分配错误并且需要保存用户状态以免丢失工作时。关键是在程序启动时分配足够大的内存块，以允许完整的文档保存操作。当new处理器被触发时，你释放此块，保存文档，重启应用程序，并让它重新加载保存的文档。

- 抛出异常。C++标准规定，如果你从new处理器抛出异常，它必须是bad_alloc异常，或从bad_alloc派生的异常。例如：

- 你可以编写并抛出一个document_recovery_alloc异常，继承自bad_alloc。这个异常可以在你的应用程序的某个地方被捕获，以触发文档保存操作和应用程序重启。

- 你可以编写并抛出一个please_terminate_me异常，派生自bad_alloc。在你的顶层函数中——例如main()——你捕获这个异常并通过从顶层函数返回来处理它。建议通过从顶层函数返回来终止程序，而不是调用exit()。

- 设置不同的new处理器。理论上，你可以有一系列new处理器，每个处理器尝试创建内存，如果失败则设置不同的new处理器。但是，这种场景通常比有用更复杂。

如果你在new处理器中不做这三件事之一，任何内存分配失败都会导致无限循环。

如果有些内存分配可能会失败但你不希望调用new处理器，你可以在调用new之前暂时将new处理器重新设置为默认的nullptr。

你通过调用set_new_handler()来设置new处理器，它在<new>头文件中声明。以下是一个记录错误消息并抛出异常的new处理器示例：

```cpp
class please_terminate_me : public bad_alloc { };
void myNewHandler()
{
    cerr << "Unable to allocate memory." << endl;
    throw please_terminate_me();
}
```

new处理器不接受参数且不返回值。这个new处理器抛出一个please_terminate_me异常，如前面列表中的第二个要点所建议的。

你可以这样设置这个new处理器：

```cpp
int main()
{
    try {
        // Set the new new_handler and save the old one.
        new_handler oldHandler = set_new_handler(myNewHandler);
        // Generate allocation error
        size_t numints = numeric_limits<size_t>::max();
        int* ptr = new int[numints];
        // Reset the old handler
        set_new_handler(oldHandler);
    } catch (const please_terminate_me&) {
        cerr << "FILE: <" << __FILE__ << " LINE: "
             << __LINE__ << " Terminating program." << endl;
        return 1;
    }
    return 0;
}
```

请注意，new_handler是set_new_handler()所接受的函数指针类型的typedef。

## 构造函数中的错误

在C++程序员发现异常之前，他们常常被错误处理和构造函数难住。如果构造函数无法正确构造对象怎么办？构造函数没有返回值，因此标准的预异常错误处理机制不起作用。没有异常，你所能做的最好是在对象中设置一个标志，指明它未被正确构造。你可以提供一个名为`checkConstructionStatus()`的方法，返回该标志的值，并希望客户端在构造对象后记得调用该方法。

异常提供了一个更好的解决方案。你可以从构造函数中抛出异常，尽管你不能返回值。使用异常，你可以轻松地告诉客户端对象构造是否成功。但是，有一个主要问题：如果异常离开构造函数，该对象的析构函数将永远不会被调用！因此，你必须小心在允许异常离开构造函数之前，在构造函数中清理任何资源并释放任何已分配的内存。这个问题与任何其他函数中的问题相同，但在构造函数中更微妙，因为你习惯于让析构函数负责内存释放和资源释放。

本节以Matrix类模板为例，描述了构造函数正确处理异常的情况。请注意，此示例使用名为`mMatrix`的原始指针来演示问题。在生产质量的代码中，你应该避免使用原始指针，例如，通过使用标准库容器。Matrix类模板的定义如下：

```cpp
template <typename T>
class Matrix
{
public:
    Matrix(size_t width, size_t height);
    virtual ~Matrix();
private:
    void cleanup();
    size_t mWidth = 0;
    size_t mHeight = 0;
    T** mMatrix = nullptr;
};
```

Matrix类的实现如下。请注意，第一次对`new`的调用没有用`try/catch`块保护。第一次`new`抛出异常并不重要，因为构造函数尚未分配任何其他需要释放的内容。但是，如果后续任何`new`调用抛出异常，构造函数必须清理已经分配的所有内存。然而，它不知道`T`构造函数本身可能抛出什么异常，因此它通过`...`捕获任何异常，然后将捕获的异常嵌套在`bad_alloc`异常中。请注意，第一次`new`调用分配的数组使用`{}`语法进行零初始化，即每个元素都将是`nullptr`。这使得`cleanup()`方法更简单，因为允许对`nullptr`调用`delete`。

```cpp
template <typename T>
Matrix<T>::Matrix(size_t width, size_t height)
{
    mMatrix = new T*[width] {}; // Array is zero-initialized!
}
```

