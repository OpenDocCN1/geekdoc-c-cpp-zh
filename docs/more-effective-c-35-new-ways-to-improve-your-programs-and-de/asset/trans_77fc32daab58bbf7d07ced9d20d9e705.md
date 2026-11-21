

这样做可以使 BookEntry 的构造函数在存在异常时具有泄漏安全性，并且它允许我们使用成员初始化列表来初始化 theImage 和 theAudioClip：

```cpp
BookEntry::BookEntry(const string& name,
             const string& address,
             const string& imageFileName,
             const string& audioClipFileName)
    : theName(name), theAddress(address),
      theImage (imageFileName != ""
        ? new Image(imageFileName)
        : 0),
      theAudioClip(audioClipFileName != ""
        ? new AudioClip(audioClipFileName)
        : 0)
{ }
```

在这种设计中，如果在初始化 theAudioClip 时抛出异常，theImage 已经是一个完全构造的对象，因此它会自动被销毁，就像 theName、theAddress 和 thePhones 一样。此外，因为 theImage 和 theAudioClip 现在是对象，当包含它们的 BookEntry 对象被销毁时，它们也会自动被销毁。因此，无需手动删除它们指向的内容。这大大简化了 BookEntry 的析构函数：

```cpp
BookEntry::~BookEntry()    // nothing to do!
{ }
```

这意味着你可以完全消除 BookEntry 的析构函数。

归根结底就是：如果你用相应的 auto_ptr 对象替换指针类成员，你就能在存在异常时增强构造函数对资源泄漏的防御能力，消除在析构函数中手动释放资源的需求，并允许 const 成员指针以与非 const 指针相同优雅的方式进行处理。

处理构造过程中可能出现异常的情况可能很棘手，但 auto_ptr（以及类似 auto_ptr 的类）可以消除大部分繁琐工作。使用它们留下的代码不仅易于理解，而且在面对异常时也很健壮。

## Item 11：防止异常离开析构函数。

析构函数被调用有两种情况。第一种是在“正常”条件下销毁对象，例如，当对象超出作用域或被显式删除时。第二种是在异常传播的栈展开阶段，由异常处理机制销毁对象时。

既然如此，调用析构函数时异常可能处于活动状态，也可能不处于活动状态。遗憾的是，无法从析构函数内部区分这两种情况。† 因此，你必须在保守假设异常处于活动状态的前提下编写析构函数，因为如果在另一个异常处于活动状态时，由于异常导致控制离开析构函数，C++ 会调用 terminate 函数。该函数正如其名称所暗示的那样：它会终止程序的执行。而且，它会立即终止：甚至连局部对象都不会被销毁。

例如，考虑一个用于监控在线计算机会话的 Session 类，即从登录到登出期间发生的事情。每个 Session 对象都会记录其创建和销毁的日期和时间：

```cpp
class Session {
public:
    Session();
    ~Session();
    ...
private:
    static void logCreation(Session *objAddr);
    static void logDestruction(Session *objAddr);
};
```

函数 logCreation 和 logDestruction 分别用于记录对象的创建和销毁。因此，我们可能会期望可以像这样编写 Session 的析构函数：

```cpp
Session::~Session() {
    logDestruction(this);
}
```

这看起来没问题，但考虑一下如果 logDestruction 抛出异常会发生什么。该异常不会在 Session 的析构函数中被捕获，因此会传播到该析构函数的调用者。但是，如果析构函数本身是因为抛出了其他异常而被调用的，那么 terminate 函数会自动被调用，这会让你的程序立即停止运行。

在许多情况下，这并不是你希望发生的事情。Session 对象的销毁无法被记录可能很不幸，甚至可能是极大的不便，但程序无法继续运行真的那么可怕吗？如果不是，你就必须阻止 logDestruction 抛出的异常从 Session 的析构函数中传播出去。做到这一点的唯一方法是使用 try 和 catch 块。一种天真的尝试可能是这样的：

```cpp
Session::~Session()
{
  try {
    logDestruction(this);
  }
  catch (...) {
    cerr << "Unable to log destruction of Session object "
         << "at address "
         << this
         << ".\n";
  }
}
```

但这可能比我们原来的代码并不更安全。如果 catch 块中对 operator<< 的调用之一导致抛出异常，我们就回到了原点，异常从 Session 析构函数中传播出去。

我们总可以在 catch 块内部放置一个 try 块，但这似乎有点过分。相反，如果 logDestruction 抛出异常，我们就干脆放弃记录 Session 的销毁：

```cpp
Session::~Session()
{
  try {
    logDestruction(this);
  }
  catch (...) {}
}
```

catch 块看起来什么都不做，但表象可能具有欺骗性。该块防止从 logDestruction 抛出的异常传播到 Session 析构函数之外。它只需要做到这一点。现在我们可以放心了，因为如果 Session 对象作为栈展开的一部分被销毁，terminate 不会被调用。

不允许异常从析构函数传播出去的第二个原因是，这是一种不良做法。如果从析构函数抛出异常且未在其中捕获，该析构函数将无法运行完成。（它会在抛出异常的地方停止。）如果析构函数没有运行完成，它就不会完成所有应该做的事情。例如，考虑 Session 类的一个修改版本，其中会话的创建启动数据库事务，而会话的终止结束该事务：

```cpp
Session::Session()
{
    logCreation(this); // exceptions
    startTransaction(); // start DB transaction
}
Session::~Session()
{
    logDestruction(this);
    endTransaction(); // end DB transaction
}
```

在这里，如果 logDestruction 抛出异常，Session 构造函数中启动的事务将永远不会结束。在这种情况下，我们可能可以重新排序 Session 析构函数中的函数调用来消除问题，但如果 endTransaction 可能抛出异常，我们别无选择，只能使用 try 和 catch 块。

因此，我们有两个充分的理由来防止异常从析构函数传播出去。首先，它可以防止在异常传播的栈展开阶段调用 terminate。其次，它有助于确保析构函数始终完成所有应该完成的事情。每个论据本身都很有说服力，但合在一起，论据就无懈可击了。

## Item 12：了解抛出异常与传递参数或调用虚函数的区别。

声明函数参数的语法与 catch 子句的语法几乎相同：

```cpp
class Widget { ... }; // some class; it makes no
// difference what it is

void f1(Widget w); // all these functions
void f2(Widget& w); // take parameters of
void f3(const Widget& w); // type Widget, Widget&, or
void f4(Widget *pw); // Widget*

void f5(const Widget *pw);

catch (Widget w) ... // all these catch clauses
catch (Widget& w) ... // catch exceptions of
catch (const Widget& w) ... // type Widget, Widget&, or
catch (const Widget *pw) ... // Widget*
```

你可能会因此认为，将异常从 throw 位置传递到 catch 子句基本上与将参数从函数调用位置传递到函数参数是一样的。诚然，有一些相似之处，但也存在显著差异。

让我们先从相似之处开始。函数参数和异常都可以按值、按引用或按指针传递。然而，传递参数和异常时发生的情况却截然不同。这种差异源于这样一个事实：当你调用函数时，控制最终会返回到调用位置（除非函数未能返回），但当你抛出异常时，控制不会返回到 throw 位置。

考虑一个既将 Widget 作为参数传递，又将 Widget 作为异常抛出的函数：

```cpp
// function to read the value of a Widget from a stream
istream& operator>>(istream& s, Widget& w);

void passAndThrowWidget()
{
    Widget localWidget;

    cin >> localWidget;    // pass localWidget to operator>>

    throw localWidget;     // throw localWidget as an exception
}
```

当 localWidget 传递给 operator>> 时，不会进行复制。相反，operator>> 内部的引用 w 绑定到 localWidget，对 w 的任何操作实际上都是对 localWidget 的操作。当 localWidget 作为异常抛出时，情况就不同了。无论异常是按值还是按引用捕获（它不能按指针捕获——那会是类型不匹配），都会制作 localWidget 的副本，并且是副本被传递给 catch 子句。情况必须如此，因为一旦控制离开 passAndThrowWidget，localWidget 就会超出作用域，当 localWidget 超出作用域时，其析构函数会被调用。如果 localWidget 本身被传递给 catch 子句，子句将接收到一个已销毁的 Widget，一个 ex-Widget，一个 former Widget，一个曾经是但不再是 Widget 的残骸。那将没有用处，这就是为什么 C++ 规定作为异常抛出的对象会被复制。

即使被抛出的对象不面临被销毁的危险，这种复制也会发生。例如，如果 passAndThrowWidget 将 localWidget 声明为 static，

```cpp
void passAndThrowWidget()
{
    static Widget localWidget;    // this is now static; it
                                  // will exist until the
                                  // end of the program
}
```

