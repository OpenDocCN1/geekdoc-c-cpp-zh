

## 利用指定初始化器实现返回值优化

```
Type is neither copy nor movable
struct NonCopyableOrMoveable {
  NonCopyableOrMoveable() = default;
  NonCopyableOrMoveable(const NonCopyableOrMoveable&) = delete;
  NonCopyableOrMoveable(NonCopyableOrMoveable&&) = delete;
  operator=(const NonCopyableOrMoveable&) = delete;
  operator=(NonCopyableOrMoveable&&) = delete;
  ~NonCopyableOrMoveable() = default;
};

NonCopyableOrMoveable RVO()
{
  return {}; // This is where RVO happens
}

void Use()
{
  // The return-object is created directly at myValue
  auto myValue = RVO();
}
```

我们有一个名为 NonCopyableOrMoveable 的结构体，正如名称所示，它既不可复制也不可移动，因为我们删除了所需的特殊成员。然而，这段代码可以正常编译。原因是编译器执行了一项优化。编译器不是在函数 RVO 的栈上创建返回对象，而是在返回对象被赋值的位置直接创建它。这样就为我们节省了一次可能代价高昂的赋值操作。自 C++17 起，此优化是强制性的。

我们可以通过在返回语句中创建对象来利用指定初始化器，从而获得 RVO 的好处，如图 8 所示。

```cpp
Point GetThePoint() {
    return {.y = 3, .z = 4};
}
```

另一个应用是将元素推入 std::vector 或其他 STL 容器。

```cpp
auto GetVectorOfPoints()
{
    std::vector<Point> points();

    // Create a Point in-place of a container
    points.emplace_back(Point{.y = 5, .z = 6});

    return points;
}
```

图 A 中的模式与返回语句相同。得益于指定初始化器，我们可以直接在 emplace_back 调用中仅初始化对象的部分成员来创建该对象。

另一个额外的优势是可读性。通过显式命名成员及其值，代码可以变得更易读且更不容易出错。

### 8.2.5 C++ 中的命名参数：带指定初始化器的聚合体

我们之前看到的 const 的优势在于，我们可以通过指定初始化器用单条语句创建并初始化聚合体，这还有更多优势。之前，我只讨论过将对象设为 const，但还有更多地方，用单条语句创建对象是有益的。

考虑以下函数 FileAccess，它可以打开文件进行写入或仅读取，并可以关闭它：

```cpp
void FileAccess(bool open, bool close, bool readonly);

void Use()
{
    FileAccess(true, false, true);
}
```

在第 232 页的清单 8.13 中，连同函数，我们看到了调用该函数的样子。我怀疑是否有人能分辨哪个 bool 是用来做什么的，以及这些值在这里是否合理。我想到了一个代码审查场景，你必须审查该代码并为生产环境批准它。有些编码风格要求你将参数名作为注释放在值旁边。LLVM 就是如此。使用代码看起来如下：

```cpp
FileAccess(/*open*/ true, /*close*/ false, /*readonly*/ true);
```

编译器会忽略注释。注释随着时间的推移可能会出错。维护所有调用位置并确保参数注释仍然反映当前情况是有挑战性的。对我来说，阅读像前一个清单中这样的内联注释很困难，但这可能只是因为我不习惯这种风格。注释随着时间的推移可能会出错这一事实要重要得多。

如果我们不提供三个各自的 bool 类型参数，而是提供一个名为 FileAccessParameters 的单一聚合体，将所有参数作为其成员，那会怎样？那么 FileAccess 将该聚合体作为参数，如下所示：

```cpp
struct FileAccessParameters {
    bool open;
    bool close;
    bool readonly;
};

void FileAccess(const FileAccessParameters& params);
```

在调用方，我们当然可以只传递一个作为函数参数创建的临时 FileAccessParameters 对象。这样，我们没有任何收获。然而，我们现在可以在创建对象时使用指定初始化器。以下是这个版本：

```cpp
FileAccess(.open = true, .close = false, .readonly = true);
```

代码变得清晰。代码中没有可能出错的不必要的注释。将聚合体作为函数参数并结合指定初始化器，可以被视为 C++ 中命名参数的穷人解决方案。

带指定初始化器的聚合体可以是为函数建模可选参数的一种好方法。使用默认参数时，我们总是必须从左到右填充它们，无论我们是否想要设置第一个参数。我们可以省略聚合体的成员，正如我们所见。这在这样的情况下增加了灵活性。

对于大量参数，我认为带指定初始化器的聚合体是一个不错的选择。然而，我也想在此指出，到处使用强类型而不是 bool 可以进一步提高代码的健壮性。

### 8.2.6 重载决议与指定初始化器

C++ 有而 C 没有的另一个元素是重载决议。如果我们有一个接受聚合体的函数，并且决定只使用花括号而不显式命名类型，就会发生这种情况。以下是一个说明这种情况的示例：

```cpp
struct Point2D {
  int X;  // Note that this is a capital X
  int y;
};

// Two functions which overload
void Add(const Point& p, int v);
void Add(const Point2D& p, int v);

void Use()
{
  Add({.X = 3, .y = 4}, 3);  // Fine, selects Point2D
  Add({.y = 4, .x = 3}, 3);  // Fine, selects Point

  // Will not compile as solely .y is ambiguous
  // Add({.y = 4}, 3);
}
```

这里 Point 是之前拥有三个成员 y、x、z 的结构体。两个 Add 函数分别用于 Point 或新的聚合体 Point2D。后者使用大写 X。如果我们现在使用图 3 和 4 中所示的三种不同方式调用 Add，它们可以工作，因为有 X 和 x。这有助于编译器解析我们指的是哪种类型。如果没有这一点，重载将是歧义的，如图 4 所示。仅使用 .y（作为指定初始化器是没问题的），编译器在调用 Add 时会将 Point 和 Point2D 都视为可能创建的类型。这是编译器无法解决的歧义。简化来说，如果我们通过查看初始化就能区分指的是哪种类型，编译器也能做到。

这种行为的原因是，在重载决议期间，指定符的顺序无关紧要。这就是为什么以 .x=3, .y=4 开始对我们没有帮助，无法告诉编译器我们希望创建一个 Point2D。

### 8.3 聚合体的直接初始化

C++20 使初始化更加一致，尽管这仍然是一个可以迅速填满书籍的 C++ 主题。自 C++11 起，除了圆括号外，我们还有许多情况下的花括号初始化。自那时起，关于应该使用哪种方式以及哪种最好，总是存在争论。有点遗憾的是，花括号初始化也被称为统一初始化。当时的梦想是为程序员提供一种唯一的初始化形式，取代所有其他形式并可以统一使用。结果证明这只是一个梦想。

### 8.3.1 初始化形式：花括号或圆括号初始化

花括号初始化的好处是防止缩窄转换并执行默认或零初始化。但它也有一些缺点。以下是一个常见的例子：

```cpp
std::vector<int> v1(35);  // Using parentheses
std::vector<int> v2{35};  // Using curly braces
```

在示例中，我们看到在 A 中尝试使用圆括号初始化 std::vector，在 B 中使用花括号。第一种初始化创建一个包含 35 个元素（全部设为零）的 std::vector。第二种形式创建一个包含 1 个元素（值为 35）的 std::vector。我们可以得出结论，这与预期的程序流程存在微小差异。原因是花括号初始化也被称为列表初始化。它有能力触发接受 std::initializer_list 的构造函数。std::vector 只是其中一个例子，这会导致巨大的混淆，并且难以看穿。

还有一个稍微更微妙的情况。我们已经玩过 Point 聚合体了。现在假设我们想要创建一个 Point 的 unique_ptr。作为知识渊博的程序员，我们知道要始终使用 std::make_unique。好吧，这对你来说可能有点无聊，再跟我待一分钟。以下是我相信你们都熟悉并写过几十遍的代码：

```cpp
auto pt = std::make_unique<Point>(4, 5);
```

现在的问题是，不是它做什么，而是它是否能编译？不要搜索缺少的分号之类的东西。C++ 语法是正确的。然而，你心爱的编译器在 pre-C++20 模式下的回答是一个不错但难以阅读的错误消息：

```
In file included from <source>:1:
include/c++/v1/memory:2793:32: error: no matching constructor
for initialization of 'Point'
return unique_ptr<Tp>(new (_VSTD::forward<Args>(__args)...))
^
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
<source>:11:18: note: in instantiation of function template
specialization 'std::make_unique<Point, int, int>' requested
here
auto pt = std::make_unique<Point>(4, 5);
^
<source>:3:8: note: candidate constructor (the implicit copy
constructor) not viable: requires 1 argument, but 2 were
provided
struct Point {
^
<source>:3:8: note: candidate constructor (the implicit move
constructor) not viable: requires 1 argument, but 2 were
provided
```

