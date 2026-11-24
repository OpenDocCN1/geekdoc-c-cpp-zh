
构建期间的成员，其捕获在未求值上下文中不可用。

## 7.4 泛型代码中的 Lambda

现在，图书出版商可能不仅仅出版图书。他们还出版杂志和其他材料，所有这些都有 ISBN。由于它们是不同的出版类型，我们希望为它们拥有不同的类型。我们不仅希望有 Book，还希望有例如 Magazine：

```cpp
struct Magazine {
    std::string name;
    std::string isbn;
};
```

有了这个额外的类型，新的用例是拥有一个更通用的映射，它可以与 Book 和 Magazine 一起工作，使得以下代码可以正常运行。

```cpp
const Book effectiveCpp{"Effective C++", "978-3-16-148410-0"};
const Book fpCpp{"Functional Programming in C++",
                 "978-3-20-148410-0"};

const Magazine ix{"IX", "978-3-16-148410-0"};
const Magazine overload{"overload", "978-3-20-148410-0"};

const Price normal{34.95};
const Price reduced{24.95};

MapSortedByIsbn<Book, Price> book2Price{{effectiveCpp, normal},
                                         {fpCpp, normal}};
MapSortedByIsbn<Magazine, Price> magazine2Price{
    {ix, reduced},
    {overload, normal}
};
```

要使清单 7.11 中的代码成为可能，需要对 MapBookSortedByIsbn 进行一些更新，因为它目前仅适用于图书。为了使 MapBookSortedByIsbn 更加灵活，一部分是要求将键的类型作为模板参数。有了这一点，我们可以用新名称反映这种新的灵活性，将 MapBookSortedByIsbn 重命名为 MapSortedByIsbn，因为我们现在可以为 Book 和 Magazine 创建映射：

为了使代码编译，我们还需要更改第二部分，即比较 lambda。在之前的版本中，它接受两个参数，两者都是 Book 类型。不用说，当类型为 Magazine 时，这将无法编译。为了使之前的版本工作，我们可以回退到 C++14 泛型 lambda。通过将之前的 Book 参数改为 auto，代码可以编译：

```cpp
template<typename KEY, typename VALUE>
using MapSortedByIsbn = std::map<
KEY,
VALUE,
decltype([](const auto& a,
const auto& b) { return a.isbn > b.isbn; }>);
```

## 7.1 C++14：泛型 lambda

泛型 lambda 是 C++14 的一项特性。它们允许将 auto 用作参数类型。在 C++20 之前，lambda 是 auto 作为参数类型有效的唯一位置。它本质上生成一个模板化的调用运算符，其中每个 auto 参数成为模板类型参数，从而允许 lambda 以任何类型调用。

### 7.4.1 带模板头的 lambda

我们在上一节中创建的版本目前工作正常。然而，还有改进的空间。我们之前定义比较 lambda 接受的两个参数为相同类型，即 Book。现在它们都是 auto，因此可以是独立的类型。std::map 不会用不同类型实例化它们，但代码可能会给人不同的印象。有使用 decltype 的丑陋变通方法来使两个参数为相同类型。不要这样做。我们也可以决定放弃 lambda，改用函数模板。在那里，我们可以表达两个参数必须为相同类型。

C++20 为 lambda 添加了带模板头的功能，类似于函数或方法。这使我们不仅可以为 lambda 提供类型参数，还可以提供 NTTP。

我们还可以拥有接受多个参数的 lambda，所有参数都为相同的模板参数类型。这与常规模板一样。语法与其他模板相同，只是我们不需要拼写出 template。模板头本身位于捕获列表之后：

```cpp
template<typename KEY, typename VALUE>
using MapSortedByIsbn =
    std::map<KEY,
             VALUE,
             decltype([]<typename T>
                      (const T& a,
                       const T& b) { return a.isbn > b.isbn; }>));
```

如您所见，通过模板头，我们可以定义模板参数 T 并将其用于 lambda 的两个参数 a 和 b。现在两个参数必须为相同类型。编译器会检查这一点，我们作为用户在查看定义时也可以看到。

### 7.4.2 可变参数 lambda

还有更多。既然我们现在有了模板头，就可以将模板的常规功能应用于 lambda。假设我们有一个具有可变数量参数的泛型 lambda。没错，这也适用于 C++14 的泛型 lambda。请记住，在底层它们是模板。auto 参数对此是一个提示。这个可变参数泛型 lambda 应该现在将其参数转发到另一个函数。为什么？因为我们需要先插入另一个参数，然后是传递的参数：一种 lambda 技术，通常称为偏函数应用。

让我们为车辆编写一个 print 函数，允许转向和制动系统记录诊断信息。我们将这个 print 函数设为可变模板，接受任意数量的参数。这个函数可以直接使用。但是，为了识别日志来源（转向系统或制动系统），我们希望将来源作为第一个参数插入。直接的解决方案是将我们需要的来源作为每个 print 调用的第一个参数。这有效，但隐藏了一些风险。

在最简单的解决方案中，我们反复复制来源名称。存在非零的可能性，即人们最终会以不同的方式拼写来源。一种缓解措施是创建一个全局变量，例如 originSteering，将来源放在其中，以便可以使用该变量。更好，但现在我们有一个全局变量，它有自己的缺点，例如初始化顺序。此外，print 仍然可以在没有来源的情况下被调用。当你获得一个跟踪并需要识别其来源时，你想打赌只有一个地方发生了这种情况吗？根据我的经验，很可能不止一个地方。

```cpp
 Passing differently spelled origins
 print("Steering's", "angle's", 90);
 print("steering's", "angle's", 75);

 Declaring a global variable for the steering origin
 static const auto originSteering("Steering's");

 Ok, use of the global variable
 print(originSteering, "angle's", 90);

 Passing steering instead of Steering
 print("steering's", "angle's", 75);
```

所有这些方法都有缺点。即使有用于来源的全局变量，用户仍然可以传递一个普通字符串。print 的 API 并不明显。即使在用户传递全局来源变量的情况下，第二个参数仍然是来源的一部分，还是日志消息的一部分？在这里，lambda 可以是一个解决方案。

```cpp
 auto getNamedLogger(const std::string origin)
 {
     return [=](auto... args) {
         print(origin,
             Forward the arguments using decltype to retrieve the type
             std::forward<decltype(args)>(args)...);
     };
 }
```

### 完美转发

由于我们有 C++11 的移动操作，我们可以完美转发对象。这个术语归结为这样一个事实：副本（以及随之而来的潜在分配和释放）被减少，无论是针对临时对象，还是针对我们不再打算使用的对象。

如您所见，我们有一个名为 getNamedLogger 的函数，它接受来源作为参数，并返回一个泛型可变 lambda，该 lambda 将来源作为副本捕获。这样，用户可以创建一个命名日志记录器，传递来源，并稍后以不同数量的参数调用返回的对象。来源始终首先打印。为了使此解决方案更高效，我们可以在 getNamedLogger 返回的 lambda 内部使用完美转发。我们不必这样做，但可以在转发字符串或其他资源密集型对象时避免一些副本，节省额外的分配和副本。第 212 页上的清单 7.15 是一个可能的 C++17 实现，它使用完美转发。

现在，可以通过调用 getNamedLogger 并传入例如 "Steering" 作为参数来使用 getNamedLogger，为转向齿轮创建一个日志记录器。我们将结果存储在 auto 变量 steeringLogger 中。之后，我们可以像常规函数一样使用和调用 steeringLogger。我们可以传递一个或多个值，这些值由 getNamedLogger 为我们创建的 lambda 内部的 print 函数处理。好处是，用户引用变量 steeringLogger 和 brakeLogger，而不需要知道 getNamedLogger 以及为哪个系统传递什么值作为来源。

```cpp
// Logger for steering
auto steeringLogger = getNamedLogger("Steering"s);
// Logger for brakes
auto brakeLogger = getNamedLogger("Brake"s);

steeringLogger("angle"s, 90); // Log a steering-related message
```

### 7.4.3 转发可变参数 lambda 参数

请记住，auto 代表一个模板参数。我们可以对其应用 decltype 以获取类型，并将其提供给 std::forward。诚然，这是一个小代价
