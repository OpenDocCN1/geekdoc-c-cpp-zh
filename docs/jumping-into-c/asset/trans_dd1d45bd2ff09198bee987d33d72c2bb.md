

```
class ChessBoard
{
public:
    ChessPiece getPiece (int x, int y);
    PlayerColor getMove ();
    void makeMove (int from_x, int from_y, int to_x, int to_y);

private:
    ChessPiece _board [ 8 ][ 8 ];
    PlayerColor _whose_move;
};

// Method definitions are exactly the same!
ChessPiece ChessBoard::getPiece (int x, int y)
{
    return _board [ x ][ y ];
}

PlayerColor ChessBoard::getMove ()
{
    return _whose_move;
}

void ChessBoard::makeMove (int from_x, int from_y, int to_x, int to_y)
{
    // normally, we'd want some code that validates the move first
    _board [ to_x ][ to_y ] = _board [ from_x ][ from_y ];
    _board [ from_x ][ from_y ] = EMPTY_SQUARE;
}
```

示例代码 57：class.cpp

请注意，这个类声明与我们之前的结构声明非常相似，但有一个主要区别。我使用了两个新关键字：**公共** 和 **私有**。在关键字 public 之后声明的任何内容都可供任何人用于对象（在此例中，即方法 getPiece、getMove 和 makeMove）。以 private 开头的部分中的任何内容只能由作为 ChessBoard 类一部分实现的方法访问（_board 和 _whose_move）。

67 我还在类的每个私有元素前加上了下划线，以便更容易辨别哪些是私有的，但这并不是 C++ 的要求。起初看起来有点丑陋，但我发现读代码时这会带来很大不同！如果你遵循这个约定，只需确保下划线后不使用大写字母；这个前缀可能会导致某些编译器出现冲突。只要在声明私有字段或方法时坚持在下划线后使用小写字母，就没问题。

顺便说一句，你可以随意在 public 和 private 之间切换。这个类声明使完全相同的内容变为 public：

```
class ChessBoard
{
public:
    ChessPiece getPiece (int x, int y);

private:
    ChessPiece _board [ 8 ][ 8 ];
    PlayerColor _whose_move;

public:
    int getMove ();
    void makeMove (int from_x, int from_y, int to_x, int to_y);
};
```

在我的代码中，我总是先以 public 部分开始，然后是 private 部分。这强调了 public 部分是为类的用户（其他程序员）准备的，因为它是类用户首先看到的内容。

68 这些用户当然是其他程序员，而不是软件的最终用户。在许多情况下，未来你将是自己类的用户。

## 声明类的实例

声明类的实例就像声明结构的实例一样：

```
ChessBoard b;
```

对类进行方法调用也完全相同：

```
b.getMove ();
```

不过，有一个微小的术语差异。当你声明特定类的新变量时，该变量通常称为对象。"对象"一词应让人联想到现实世界中的事物，例如方向盘——它暴露了一个相当窄的接口，隐藏了大量复杂性。当你想让汽车向左转时，你会转动方向盘——你不必担心齿轮如何工作。你只需要转动方向盘并踩下油门。所有细节都隐藏在基本用户界面之后。在 C++ 中，对象实现的所有细节都隐藏在一组 public 函数调用之后——这些函数构成了它的"用户界面"。一旦你定义了接口，你的类就可以随意实现它——数据如何表示，方法如何实现，由你决定。

## 类的职责

在 C++ 中创建类时，请将其视为创建一种新变量——一种新数据类型。你的新类型就像 int 或 char 一样，但功能更强大。你已经见过这个想法了——在 C++ 中，string 是一个类，string 类实际上是一种你可以使用的新数据类型。当你考虑创建新数据类型时，public 和 private 的概念就非常合理：你想提供某些特定功能和特定接口。例如，string 提供显示自身、处理子字符串或单个字符、以及获取长度等基本属性的能力。string 如何实现其实并不重要。

如果你认为创建类就是定义一种新类型，那么首先要做的就是弄清楚你希望什么是 public：你希望你的类做什么。任何 public 的内容都可以被使用该类的任何程序员使用——你应该将其视为接口，就像函数有一个由其参数和返回值组成的接口一样。这是你需要仔细考虑的事情，因为一旦开始使用接口，更改接口将需要更改该接口的所有用户。由于方法是 public，可能会有非常多的调用者——你没有简单的方法来限制需要多少更改。没有人会想出一种全新的开车方式，因为每个人都得重新学习如何开车！但提出一种新的发动机类型（例如，从纯汽油动力转为混合动力）是可以的，因为它不改变接口，只改变实现。

一旦你有了基本的 public 接口，就应该开始考虑如何实现构成接口的 public 方法。任何你想用来实现 public 方法但不需要 public 的方法或字段，都应该设为 private。

与 public 接口相反，private 方法和数据易于更改。类的这些 private 成员仅可供类的方法（包括 public 方法和 private 方法）使用。通过将实现细节设为 private，如果你决定重新实现类的功能，以后有机会更改它们。（第一次就把它做完全正确非常困难！）只要记住混合动力汽车！

我的建议很简单：永远不要将数据字段设为 public，绝对不要，并且默认将方法设为 private，只有在你确信该方法应该属于 public 接口时才将其移动到 public 接口。从 private 到 public 很容易——从 public 到 private 很难——你不能把瓶中的精灵放回去。如果你需要提供对特定字段的访问，请编写方法来获取和设置值（这些方法通常称为 **获取器（getters）**，用于读取变量，以及 **设置器（setters）**，用于写入变量）。

永远不将数据字段设为 public 可能看起来有些过分。难道你不得不编写大量的获取器和设置器，编写许多像 `getMove` 这样仅仅返回私有数据字段（例如 `_whose_move`）的函数吗？

是的，有时确实如此。但编写这些方法的微小成本，远远小于当你意识到需要修改简单的获取器以添加某种功能时所遇到的麻烦。例如，你可能决定从在变量中存储值改为从其他变量计算该值。如果没有获取器，而是让每个人都作为 public 字段访问数据，那你就束手无策了。

你可以举出一些可以安全设为 public 的字段示例。但我的建议是不要尝试——你前面省了一点敲键盘的功夫，却可能在后面带来非常大的麻烦，而猜错的后果是一种你无法轻易更改的糟糕设计。

## private 到底是什么意思？

仅仅因为某物被声明为 private，并不意味着有任何安全保证。类的 private 字段存储在内存中，就像 public 字段一样，通常就紧挨着它们；任何代码都可以使用花哨的指针技巧来读取该数据。操作系统和语言都不保证保护 private 数据免受恶意第三方的访问。将数据标记为 private 允许编译器防止意外使用 private 数据——而不是强制执行安全保证。尽管它不提供安全保证，但仍然很有用。

顺便说一句，使用 public 方法来隐藏 private 数据有一个常用的编程术语：**封装**。**封装** 意味着隐藏你的实现（将其封装），以便类的用户只使用一组特定的方法，这些方法构成了类的接口。"数据隐藏"或"实现细节"等短语更形象，但 封装 是你会遇到的一个术语。现在你知道它的含义了。

