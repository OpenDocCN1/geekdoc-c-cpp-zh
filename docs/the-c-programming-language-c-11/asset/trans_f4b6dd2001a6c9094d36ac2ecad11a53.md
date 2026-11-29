

```
struct Red_black_balance {
  // ...
  template<typename Node> static void add_fixup(Node* x);
  template<typename Node> static void touch(Node* x);
  template<typename Node> static void detach(Node* x);
};
```

显然，我们希望说明 `node_base` 的参数需要满足什么要求，但 balancer 并非旨在成为一个广泛使用且易于理解的接口；它仅旨在作为平衡树特定实现的一个细节来使用。balancer 这一想法（我不愿使用“概念”这个词）不太可能在其他地方使用，甚至不太可能在平衡树实现的重大重写中保持不变。要准确界定 balancer 的精确语义将很困难。首先，`Balancer` 的语义将在很大程度上取决于 `Node` 的语义。在这些方面，`Balancer` 与一个合适的概念（例如 `Random_access_iterator`）不同。然而，我们仍然可以使用 balancer 的最小规范，即“在节点上提供这三个函数”，作为对 `node base` 参数的约束。

注意“语义”在概念讨论中不断出现的方式。我认为，“我能写出半形式化的语义吗？”是决定某事物是一个概念，还是仅仅是对类型（或一组类型）的一组临时约束时最有帮助的问题。如果我能写出有意义的语义规范，那么我就有一个概念。否则，我拥有的是一个约束，它可能有用，但不应期望它稳定或广泛有用。

## 24.4 使概念具体化

不幸的是，C++ 没有用于直接表达概念的特定语言设施。然而，仅将“概念”作为设计表示法并以注释的形式非正式地呈现并非理想。首先，编译器不理解注释，因此仅作为注释表达的要求必须由程序员检查，无法帮助编译器提供良好的错误消息。经验表明，即使没有直接的语言支持，概念也无法完美表示，但我们可以使用对模板参数属性进行编译时检查的代码来近似它们。

概念是一个谓词；也就是说，我们将概念视为一个编译时函数，它查看一组模板参数，如果它们满足概念的要求则返回 `true`，否则返回 `false`。因此，我们将概念实现为一个 `constexpr` 函数。在这里，我将使用术语 constraints `check` 来指代对一组类型和值检查概念的 `constexpr` 谓词的调用。与合适的概念不同，约束检查不涉及语义问题；它只是检查关于语法属性的假设。

```
template<typename C>
class String {
  static_assert(Ordered<C>(), "String's character type is not ordered");
  // ...
};
```

当为类型 `X` 实例化 `String<X>` 时，编译器将执行 `static_assert`。如果 `Ordered<X>()` 返回 true，编译将继续，生成与没有断言时完全相同的代码。否则，将生成错误消息。

乍一看，这作为一种变通方案看起来相当合理。我宁愿这样说：

```
template<Ordered C>
class String {
    // ...
};
```

然而，那是未来的事，所以让我们看看如何定义谓词 `Ordered<T>()`：

```
template<typename T>
constexpr bool Ordered()
{
    return Regular<T>() && Totally_ordered<T>();
}
```

也就是说，如果一个类型既是 regular 又是 totally_ordered，那么它就是 ordered。让我们“深入”看看这意味着什么：

```
template<typename T>
constexpr bool Totally_ordered()
{
    return Equality_comparable<T>() // has == and !=
        && Has_less<T>() && Boolean<Less_result<T>>()
        && Has_greater<T>() && Boolean<Greater_result<T>>()
        && Has_less_equal<T>() && Boolean<Less_equal_result<T>>()
        && Has_greater_equal<T>() && Boolean<Greater_equal_result<T>>();
}
```

```
template<typename T>
constexpr bool comparable()
{
    return Has_equal<T>() && Boolean<Equal_result<T>>()
    && Has_not_equal<T>() && Boolean<Not_equal_result<T>>();
}
```

因此，如果类型 T 是 regular 并提供通常的六个比较操作，则它是 ordered。比较操作必须返回可以转换为 bool 的结果。比较运算符也应具有其适当的数学含义。C++ 标准精确地规定了这意味着什么（§31.2.2.1，§iso.25.4）。

`Has_equal` 使用 `enable_if` 和 §28.4.4 中描述的技术实现。

我将约束名称大写（例如，Regular），尽管这违反了我的“内部风格”，即大写类型和模板名称，但不大写函数。然而，概念比类型更基本，因此我感到需要强调它们。我还将它们放在一个单独的命名空间（Estd）中，希望非常相似的名称最终会成为语言或标准库的一部分。

深入研究有用概念集后，我们可以定义 Regular：

```
template<typename T>
concept bool Regular()
{
    return Equality_comparable<T>() && Equality_comparable<T>();
}
```

`Equality_comparable` 为我们提供 `==` 和 `!=`。Semiregular 是表达一种类型没有不寻常技术限制的概念的概念：

```
template<typename T>
concept bool Semiregular()
{
    return Destructible<T>()
    && Default_constructible<T>()
    && Move_constructible<T>()
    && Move_assignable<T>()
    && Copy_constructible<T>()
    && Copy_assignable<T>();
}
```

Semiregular 既可以移动也可以复制。这描述了大多数类型，但存在无法复制的类型示例，例如 `unique_ptr`。然而，我不知道有有用的类型可以复制但不能移动。既不能移动也不能复制的类型，例如 `type_info`（§22.5），非常罕见，往往反映系统属性。

我们也可以对函数使用约束检查；例如：

```
template<typename C>
ostream& operator<<(ostream& out, String<C>& s)
{
    static_assert(Streamable<C>(),"String's character not streamable");
    out << "\"";
    for (int i=0;i<s.size();++i) out << s[i];
    out << "\"";
}
```

String 的输出运算符 `<<` 所需的概念 `Streamable` 要求其参数 `C` 提供输出运算符 `<<`：

```
template<typename T>
concept bool Streamable()
{
    return Input_streamable<T>() && Output_streamable<T>();
}
```

也就是说，`Streamable` 测试我们是否可以为一种类型使用标准流 I/O（§4.3，第 38 章）。

通过约束检查模板检查概念有明显的弱点：

- 约束检查放在定义中，但它们实际上应该放在声明中。也就是说，概念是抽象接口的一部分，但约束检查只能在其实现中使用。
- 约束检查作为约束检查模板实例化的一部分进行。因此，检查可能发生在我们希望的时间之后。特别是，我们希望编译器能保证在第一次调用点完成约束检查，但如果没有语言更改，这是不可能的。
- 我们可能会忘记插入约束检查（尤其是对于函数模板）。
- 编译器不会检查模板实现是否仅使用其概念中指定的属性。因此，模板实现可能通过约束检查，但仍然无法通过类型检查。
- 我们无法以编译器能理解的方式指定语义属性（例如，我们使用注释）。

添加约束检查使模板参数的要求变得明确，如果约束检查设计良好，它会导致更易理解的错误消息。如果我们忘记插入约束检查，我们将回到对模板实例化生成的代码进行普通类型检查。这可能令人遗憾，但并非灾难性。这些约束检查是一种使基于概念的设计检查更加健壮的技术，而不是类型系统的组成部分。

如果需要，我们可以将约束检查放在几乎任何地方。例如，为了保证特定类型针对特定概念进行检查，我们可以将约束检查放在命名空间作用域中（例如，全局作用域）。例如：

```
static_assert(Ordered<std::string>(), "std::string is not Ordered"); // will succeed
static_assert(Ordered<String<char*>>(), "String<char*> is not Ordered"); // will fail
```

第一个 `static_assert` 检查标准 `string` 是否是 `Ordered`（它是，因为它提供 `==`、`<=` 和 `<`）。第二个检查我们的 `String` 是否是 `Ordered`（它不是，因为我“忘了”定义 `<`）。使用这样的全局检查将执行约束检查，而不论我们是否在程序中实际使用该模板的特定特化。取决于我们的目的，这可能是优势也可能是麻烦。这样的检查迫使在程序的特定点进行类型检查；这通常有利于错误隔离。此外，这样的检查可以帮助单元测试。然而，对于使用多个库的程序，显式检查很快会变得难以管理。

成为 `Regular` 是一种类型的理想状态。我们可以复制 regular 类型的对象，将它们放入 `vector` 和数组中，比较它们等等。如果一个类型是 `Ordered`，我们还可以在集合中使用其对象，对此类对象的序列进行排序等等。因此，我们回过头来改进我们的 `String` 使其成为 `Ordered`。特别是，我们添加 `<` 以提供字典序排序：

```
template<typename C>
bool operator<(const String<C>& s1, const String<C>& s2)
{
    static_assert(Ordered<C>(),"String's character type not ordered");
    bool eq = true;
    for (int i=0; i<s1.size() && i<s2.size(); ++i) {
        if (s2[i]<s1[i]) return false;
        if (s2[i]!=s1[i]) eq = false;
    } // not s1==s2
    if (s2.size()<s1.size()) return false; // s2 is shorter than s1
    if (s1.size()==s2.size() && eq) return false; // s1==s2
    return true;
}

