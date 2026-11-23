

## 使用指针

你可以通过显式分配内存来将任何内容放在堆上。例如，要将一个整数放在堆上，你需要为它分配内存，但首先你需要声明一个指针：

```
int* myIntegerPointer;
```

int 类型后面的 * 表示你声明的变量引用或指向某个整数内存。可以把指针看作是一支指向动态分配的堆内存的箭头。它目前还没有指向任何特定的东西，因为你尚未将其分配给任何对象；它是一个未初始化的变量。应始终避免使用未初始化的变量，尤其是未初始化的指针，因为它们指向内存中的某个随机位置。使用此类指针很可能会导致程序崩溃。这就是为什么你应该始终在声明指针的同时对其进行初始化。如果你不想立即分配内存，可以将它们初始化为空指针（nullptr——有关更多信息，请参阅“空指针常量”部分）：

```
int* myIntegerPointer = nullptr;
```

空指针是一个特殊的默认值，没有任何有效指针会拥有该值，并且在用于布尔表达式时会转换为 false。例如：

```
if (!myIntegerPointer) { /* myIntegerPointer is a null pointer */ }
```

你使用 new 运算符来分配内存：

```
myIntegerPointer = new int;
```

在这种情况下，指针指向仅包含单个整数值的地址。要访问此值，你需要解引用指针。可以将解引用理解为沿着指针的箭头找到堆上的实际值。要设置新分配的堆整数的值，你可以使用如下代码：

```
*myIntegerPointer = 8;
```

请注意，这与将 myIntegerPointer 设置为值 8 不同。你并没有更改指针；你更改的是它所指向的内存。如果你重新分配指针值，它将指向内存地址 8，这可能是随机垃圾，最终会导致程序崩溃。

在使用完动态分配的内存后，你需要使用 delete 运算符来释放内存。为了防止指针在释放其指向的内存后被使用，建议将指针设置为 nullptr：

```
delete myIntegerPointer;
myIntegerPointer = nullptr;
```

> **警告** 指针在解引用之前必须有效。解引用空指针或未初始化的指针会导致未定义行为。你的程序可能会崩溃，但也可能继续运行并开始给出奇怪的结果。

指针并不总是指向堆内存。你可以声明一个指向栈上变量（甚至另一个指针）的指针。要获取变量的指针，你使用 &（“取地址”）运算符：

```
int i = 8;
int* myIntegerPointer = &i; // Points to the variable with the value 8
```

C++ 有处理指向结构体的指针的特殊语法。从技术上讲，如果你有一个指向结构体的指针，可以先使用 * 解引用它，然后使用正常的 . 语法来访问其字段，如下面的代码所示，该代码假设存在一个名为 getEmployee() 的函数。

```
Employee* anEmployee = getEmployee();
cout << (*anEmployee).salary << endl;
```

这种语法有点混乱。-> 运算符允许你在一步中同时执行解引用和字段访问。下面的代码与前面的代码等效，但更易于阅读：

```
Employee* anEmployee = getEmployee();
cout << anEmployee->salary << endl;
```

还记得本章前面讨论过的短路逻辑概念吗？这在与指针结合使用时很有用，可以避免使用无效指针，如下面的示例所示：

```
bool isValidSalary = (anEmployee && anEmployee->salary > 0);
```

或者，稍微详细一点：

```
bool isValidSalary = (anEmployee != nullptr && anEmployee->salary > 0);
```

只有在 anEmployee 是有效指针时，才会对其进行解引用以获取薪水。如果它是空指针，则逻辑操作会短路，并且不会对 anEmployee 指针进行解引用。

## 动态分配的数组

堆也可以用于动态分配数组。你使用 new[] 运算符来为数组分配内存。

```
int arraySize = 8;
int* myVariableSizedArray = new int[arraySize];
```

这会为满足 arraySize 变量所需的足够整数分配内存。图 1-3 显示了执行此代码后栈和堆的样子。如你所见，指针变量仍然位于栈上，但动态创建的数组位于堆上。

现在内存已分配，你可以将 myVariableSizedArray 当作常规的基于栈的数组来使用。

```
myVariableSizedArray[3] = 2;
```

![](img/824a9160aaa61f71870f6e44ff1591b0_76_0.png)

当你的代码使用完数组后，应该将其从堆中移除，以便其他变量可以使用该内存。在 C++ 中，你使用 delete[] 运算符来执行此操作。

```
delete[] myVariableSizedArray;
myVariableSizedArray = nullptr;
```

delete 后面的方括号表示你正在删除一个数组！

> **注意** 避免使用 C 语言中的 malloc() 和 free()。相反，请使用 new 和 delete，或 new[] 和 delete[]。

> **警告** 为了防止内存泄漏，每次 new 调用都应该配对一个 delete 调用，每次 new[] 调用都应该配对一个 delete[] 调用。不调用 delete 或 delete[]，或调用不匹配，会导致内存泄漏。内存泄漏将在第 7 章中讨论。

## 空指针常量

在 C++11 之前，常量 NULL 用于空指针。NULL 简单地定义为常量 0，这可能会引起问题。请看下面的示例：

```
void func(char* str) { cout << "char* version" << endl; }
void func(int i) { cout << "int version" << endl; }

int main()
{
    func(NULL);
    return 0;
}
```

main() 函数以参数 NULL 调用 func()，NULL 应该是一个空指针常量。换句话说，你期望 char* 版本的 func() 以空指针作为参数被调用。但是，由于 NULL 不是指针，而是与整数 0 相同，因此会调用 int 版本的 func()。

通过引入真正的空指针常量 nullptr，解决了这个问题。下面的代码会调用 char* 版本：

```
func(nullptr);
```

## 智能指针

为了避免常见的内存问题，你应该使用智能指针，而不是“原始”指针，也称为“裸” C 风格指针。当智能指针对象超出作用域时（例如，函数执行完毕时），智能指针会自动释放内存。

以下是 C++ 中两种最重要的智能指针类型，均定义在 <memory> 和 std 命名空间中：

- std::unique_ptr
- std::shared_ptr

unique_ptr 类似于普通指针，区别在于当 unique_ptr 超出作用域或被删除时，它会自动释放内存或资源。因此，unique_ptr 对所指向的对象拥有独占所有权。unique_ptr 的一个优点是，内存和资源始终会被释放，即使执行 return 语句或抛出异常（本章后面将讨论）时也是如此。例如，当函数有多个 return 语句时，这简化了编码，因为你不必在每个 return 语句之前记住释放资源。

要创建 unique_ptr，你应该使用 std::make_unique<>()。例如，不要编写如下代码，

```
Employee* anEmployee = new Employee;
// ...
delete anEmployee;
```

而应该编写如下代码：

```
auto anEmployee = make_unique<Employee>();
```

请注意，你不再调用 delete；这会自动为你完成。auto 关键字将在本章后面的“类型推断”部分中更详细地讨论。目前，只需知道 auto 关键字告诉编译器自动推断变量的类型，这样你就不必手动指定完整类型。

unique_ptr 是一种通用智能指针，可以指向任何类型的内存。这就是为什么它是一个模板。模板需要角括号 <> 来指定模板参数。在括号之间，你需要指定希望 unique_ptr 指向的内存类型。模板将在第 12 章和第 22 章中详细讨论，但智能指针在第 1 章中介绍，以便可以在整本书中使用——如你所见，它们很易于使用。

