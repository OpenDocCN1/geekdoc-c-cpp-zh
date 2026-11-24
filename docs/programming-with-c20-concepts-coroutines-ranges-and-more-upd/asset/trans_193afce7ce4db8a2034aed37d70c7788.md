

template<typename VALUE>
using MapBookSortedByIsbn =
    std::map<Book,
             VALUE,
             A Provide the lambda in-place
             decltype([](const Book& a, const Book& b) {
                 return a.isbn > b.isbn;
             })>;

这似乎是最清晰的方式。比较定义现在位于 MapBookSortedByIsbn 内部，没有额外的符号。它不包含在周围作用域中。每当我们只需要一次比较定义时，这就是最清晰的方法。

还有另一种方法。假设我们需要多次使用 cmp 的类型。我们之前说过需要该类型。借助 using-别名和 decltype 的使用，我们可以创建一个类型，并稍后将其作为模板参数用于 std::map：

```
A Define a using alias with the compare lambda which can be reused
using cmp = decltype([](const Book& a, const Book& b) {
return a.isbn > b.isbn;
});

template<typename KEY, typename VALUE>
using MapSortedByIsbn = std::map<KEY,
             VALUE,
             cmp>; B Use the using-alias cmd
```

这两种方法看起来都是问题的自然解决方案。然而，在 C++20 之前，它们是不被允许的，因为我们无法在未求值上下文中定义 lambda。这是 C++20 解除的另一项限制，使得 lambda 成为头等公民。

请注意，decltype 表达式中（或一般未求值上下文中）的 lambda 仅适用于无捕获的 lambda。带有捕获的 lambda 在构造时需要参数，而这些捕获在未求值上下文中不可用。

## 7.4 泛型代码中的 lambda

现在，一家图书出版商可能不仅出版图书。他们还出版杂志和其他带有 ISBN 的材料。由于它们是不同的出版类型，我们希望为它们定义不同的类型。我们不仅希望有 Book，还希望有例如 Magazine：

```
struct Magazine {
    std::string name;
    std::string isbn;
};
```

有了这个额外的类型，一个新的用例是拥有一个更通用的 map，它可以与 Book 和 Magazine 一起工作，使得以下代码可以正常运行。

```
const Book effectiveCpp("Effective C++", "978-3-16-148410-0");
const Book fpCpp{"Functional Programming in C++",
                 "978-3-20-148410-0"};
const Magazine ix{"IX", "978-3-16-148410-0"};
const Magazine overload{"overload", "978-3-20-148410-0"};
const Price normal{34.95};
const Price reduced{24.95};
MapSortedByIsbn<Book, Price> book2Price{{effectiveCpp, reduced},
                                        {fpCpp, normal}};
MapSortedByIsbn<Magazine, Price> magazine2Price{
    {ix, reduced},
    {overload, normal}};
```

要使清单 7.11 中的代码成为可能，需要对 MapBookSortedByIsbn 进行一些更新，因为它目前仅适用于图书。为了使 MapBookSortedByIsbn 更加灵活，一部分要求将键的类型作为模板参数。有了这一点，我们可以用一个新名称来体现这种新的灵活性，将 MapBookSortedByIsbn 重命名为 MapSortedByIsbn，因为我们现在可以为 Book 和 Magazine 创建 map：

为了使代码编译，我们需要更改第二部分：比较 lambda。在之前的版本中，它接受两个参数，类型均为 Book。不用说，当类型为 Magazine 时，这将无法编译。为了使之前的版本工作，我们可以回退到 C++14 的泛型 lambda。通过将之前的 Book 参数改为 auto，代码可以编译：

```
template<typename KEY, typename VALUE>
using MapSortedByIsbn = std::map<
    KEY,
    VALUE,
    decltype([] (const auto& a,
               const auto& b) { return a.isbn > b.isbn; })>;
```

## 7.1 C++14: 泛型 lambda

泛型 lambda 是 C++14 的一项特性。它们允许将 auto 用作参数类型。在 C++20 之前，lambda 是 auto 作为参数类型有效的唯一位置。它本质上生成一个模板化的调用运算符，其中每个 auto 参数都成为模板类型参数，从而允许用任何类型调用 lambda。

### 7.4.1 带模板头的 lambda

我们在上一节中创建的版本目前工作正常。然而，还有可以改进的地方。我们之前定义比较 lambda 接受的两个参数为相同的类型 Book。现在它们都是 auto，因此可以是独立的类型。std::map 不会用不同的类型实例化它们，但代码可能会给人不同的印象。有使用 decltype 的丑陋变通方法来使两个参数为相同类型。不要这样做。我们也可以决定放弃 lambda，改用函数模板。在那里，我们可以表达两个参数必须为相同的类型。

C++20 为 lambda 添加了带模板头的能力，类似于函数或方法。这使我们不仅可以向 lambda 提供类型参数，还可以提供 NTTP。我们还可以拥有接受多个参数的 lambda，所有参数都具有相同的模板参数类型。这与常规模板一样。语法与其他模板相同，只是我们不需要写出 template 关键字。模板头本身位于捕获列表之后：

```
template<typename KEY, typename VALUE>
using MapSortedByIsbn =
std::map<KEY,
VALUE,
decltype([]<typename T>(const T& a,
               const T& b) { return a.isbn > b.isbn; }));
```

如您所见，借助模板头，我们可以定义模板参数 T 并将其用于 lambda 的两个参数 a 和 b。现在，两个模板参数必须为相同的类型。编译器会检查这一点，我们作为用户在查看定义时也能看到。

### 7.4.2 可变参数 lambda

还有更多。既然我们现在有了模板头，就可以将模板的常规能力应用于 lambda。假设我们有一个具有可变数量参数的泛型 lambda。没错，这也适用于 C++14 的泛型 lambda。请记住，在底层，它们就是模板。auto 参数正是对此的暗示。这个可变参数泛型 lambda 应该将其参数转发到另一个函数。为什么？因为我们需要先插入另一个参数，然后是传递的参数：这是一种 lambda 技术，通常称为偏函数应用。

让我们为车辆编写一个 print 函数，允许转向和制动系统记录诊断信息。我们将此 print 函数设为可变模板，接受任意数量的参数。此函数可以直接使用。然而，我们希望将来源作为第一个参数插入，以标识日志来源、转向或制动系统。直接的解决方案是将所需的来源作为每个 print 调用的第一个参数。这可行，但隐藏了一些风险。

在最简单的解决方案中，我们反复复制来源名称。存在非零的可能性，即人们最终会以不同的方式拼写来源。一种缓解措施是创建一个全局变量，例如 originSteering，并在其中包含来源，以便随后可以使用该变量。这更好，但现在我们有一个带有缺点的全局变量，例如初始化顺序。此外，print 仍然可以在没有来源的情况下被调用。当你获得一个跟踪并需要识别其来源时，你想打赌只有一个地方发生了这种情况吗？根据我的经验，很可能不止一个地方。

```
1 A Passing differently spelled origins
2 print("Steering's", "angle's", 90);
3 print("steering's", "angle's", 75);
4
5 B Declaring a global variable for the steering origin
6 static const auto originSteering("Steering's");
7
8 C Ok, use of the global variable
9 print(originSteering, "angle's", 90);
10
11 D Passing steering instead of Steering
12 print("steering's", "angle's", 75);
```

所有这些方法都有缺点。即使有用于来源的全局变量，用户仍然可以传递一个普通字符串。print 的 API 并不明显。即使用户传递了全局来源变量，情况也是如此。第二个参数仍然是来源的一部分，还是日志消息的一部分？在这里，lambda 可以是一个解决方案。

```
1 auto getNamedLogger(const std::string origin)
2 {
3 return [](auto... args) {
4 print(origin,
5 Forward the arguments using decltype to retrieve the type
6 std::forward<decltype(args)>(args)...);
7 };
8 }
```

> ### 完美转发
> 
> 既然有了 C++11 的移动操作，我们就可以完美转发对象。这个术语归结为这样一个事实：副本（以及随之而来的潜在分配和释放）被减少，无论是针对临时对象还是我们不再打算使用的对象。

如您所见，我们有一个名为 getNamedLogger 的函数，它将来源作为参数，并返回一个泛型可变参数 lambda，该 lambda 将来源作为副本捕获。这样，用户可以创建一个命名日志记录器，传递来源，然后稍后以不同数量的参数调用返回的对象。来源始终会被打印

