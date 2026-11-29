

class. 我们可以将 CCAImage 中的职责分离到不同的类中，并使其可测试。

## 破坏访问保护

在许多比 C++ 更新的面向对象语言中，我们可以使用反射和特殊权限在运行时访问私有变量。虽然这很方便，但说实话，这有点作弊。当我们想要打破依赖时，这非常有帮助，但我不喜欢在项目中保留访问私有变量的测试。这种子功能确实会阻止团队注意到代码变得有多糟糕。这听起来可能有点虐待狂，但我们在遗留代码库中工作时感受到的痛苦，可以成为改变的巨大动力。我们可以走偷偷摸摸的捷径，但除非我们处理根本原因——职责过重的类和纠缠不清的依赖，否则我们只是在推迟账单。当每个人都发现代码变得有多糟糕时，让它变好的成本将变得太荒谬。

## “有帮助”的语言特性案例

语言设计师常常试图让我们的生活更轻松，但他们的工作很艰巨。他们必须在编程便利性与安全性问题和安全性之间取得平衡。有些功能最初看起来是一个明确的“胜利”，能很好地平衡所有这些问题，但当我们尝试测试使用它们的代码时，我们会发现残酷的现实。

下面是一段 C# 代码，它接受来自 Web 客户端的上传文件集合。代码遍历每个文件，并返回与具有特定特征的文件关联的流列表。

```
public ArrayList getKStreams(HttpFileCollection files) {
    ArrayList list = new ArrayList();
    foreach(string name in files) {
        HttpPostedFile file = files[name];
        if (file.FileName.EndsWith(".ksr") ||
            (file.FileName.EndsWith(".txt")
            && file.ContentLength > MIN_LEN)) {
            ...
            list.Add(file.InputStream);
        }
    }
    return list;
}
```

我们想对这段代码做一些更改，也许稍微重构一下，但编写测试将会很困难。我们想创建一个 HttpFileCollection 对象并用 HttpPostedFile 对象填充它，但这不可能。首先，HttpPostedFile 类没有公共构造函数。其次，该类是密封的。在 C# 中，这意味着我们无法创建 HttpPostedFile 的实例，也无法对其进行子类化。HttpPostedFile 是 .NET 库的一部分。在运行时，其他一些类会创建此类的实例，但我们无法访问它。快速查看 HttpFileCollection 类会发现它有同样的问题：没有公共构造函数，也没有创建派生类的方法。

比尔·盖茨为什么要这样对待我们？毕竟，我们的许可证一直保持最新，而且一切都好。我不认为他恨我们。但如果他恨，嗯，也许斯科特·麦克尼利也恨，因为这不仅仅是微软语言的问题。Sun 有防止子类化的平行语法。他们在 Java 中使用 final 关键字来标记在安全性方面特别敏感的类。如果任何人都可以创建 HttpPostedFile 的子类，甚至像 String 这样的类，他们可以编写一些恶意代码，并在使用这些类的代码中传播。这是一个非常真实的危险，但 sealed 和 final 是相当极端的工具；它们让我们陷入了两难境地。

我们可以做什么来为 getXSRStreams 方法编写测试？我们不能使用 Extract Interface (362) 或 Extract Implementer (356)；HttpPostedFile 和 HttpFileCollection 类不在我们的控制之下，它们是库类，我们无法更改它们。我们在这里能使用的唯一技术是 Adapt Parameter (326)。

在这种情况下，我们很幸运，因为我们对集合所做的唯一事情就是遍历它。幸运的是，我们代码中使用的密封 HttpFileCollection 类有一个名为 NameObjectCollectionBase 的非密封超类。我们可以对其进行子类化，并将该子类的对象传递给 getXSRStreams 方法。如果我们 Lean on the Compiler (315)，这个更改是安全且容易的。

```
public ArrayList getXSRStreams(OurHttpFileCollection files) {
    ArrayList list = new ArrayList();
    foreach(string name in files) {
        HttpPostedFile file = files[name];
        if (file.FileName.EndsWith(".ksr") ||
            (file.FileName.EndsWith(".txt") &&
            file.ContentLength > MAX_LEN)) {
            ...
            list.Add(file.InputStream);
        }
    }
    return list;
}
```

## “有帮助”的语言特性案例

OurHttpFileCollection 是 NameObjectCollectionBase 的子类，而 NameObjectCollectionBase 是一个将字符串与对象关联的抽象类。

这让我们解决了一个问题。下一个问题更棘手。我们需要 HttpPostedFile 来在测试中运行 getKSRStreams，但我们无法创建它们。我们需要从它们那里得到什么？看起来我们需要一个提供几个属性的类：FileName 和 ContentLength。我们可以使用 Skin and Wrap the API (205) 来在我们与 HttpPostedFile 类之间获得一些分离。为此，我们提取一个接口 (IHttpPostedFile) 并编写一个包装器 (HttpPostedFileWrapper)：

```
public class HttpPostedFileWrapper : IHttpPostedFile
{
    public HttpPostedFileWrapper(HttpPostedFile file) {
        this.file = file;
    }

    public int ContentLength {
        get { return file.ContentLength; }
    }
    ...
}
```

因为我们有了接口，我们还可以创建一个用于测试的类：

```
public class FakeHttpPostedFile : IHttpPostedFile
{
    public FakeHttpPostedFile(int length, Stream stream, ...) { ... }

    public int ContentLength {
        get { return length; }
    }
}
```

现在，如果我们 Lean on the Compiler (315) 并更改生产代码，我们可以通过 IHttpPostedFile 接口使用 HttpPostedFileWrapper 对象或 FakeHttpPostedFile 对象，而不知道使用的是哪一个。

```
public IList GetKSStreams(OurHttpFileCollection files) {
    ArrayList list = new ArrayList();
    foreach(string name in files) {
        IHttpPostedFile file = files[name];
        if (file.FileName.EndsWith(".ksr") ||
            (file.FileName.EndsWith(".txt") &&
            file.ContentLength > MAX_LEN)) {
            ...
            list.Add(file.InputStream);
        }
    }
    return list;
}
```

唯一的麻烦是，我们必须在生产代码中遍历原始的 HttpFileCollection，包装其中包含的每个 HttpPostedFile，然后将其添加到我们传递给 getStreams 方法的新集合中。这就是安全性的代价。

说真的，很容易相信 sealed 和 final 是一个错误的想法，它们本不应该被添加到编程语言中。但真正的过错在于我们。当我们直接依赖不在我们控制之下的库时，我们就是在自找麻烦。

总有一天，主流编程语言可能会为测试提供特殊的访问权限，但与此同时，谨慎使用 sealed 和 final 等机制是件好事。当我们需要使用使用它们的库类时，最好将它们隔离在一些包装器后面，这样在我们进行更改时就有一些回旋余地。有关更多讨论和解决此问题的技术，请参见第 14 章“依赖库正在要我的命”和第 15 章“我的应用全是 API 调用”。

## 不可检测的副作用案例

理论上，为一段功能编写测试不应该太糟糕。我们实例化一个类，调用其方法，并检查结果。什么可能出错？嗯，如果我们创建的对象不与任何其他对象通信，事情可以这么简单。如果其他对象使用它，而它不使用任何其他东西，我们的测试也可以使用它，并且表现得就像我们程序的其余部分一样。但不使用其他对象的对象很少见。

程序是自我构建的。通常，我们有方法不返回值的对象。我们调用它们的方法，它们做一些工作，但我们（调用代码）永远不会知道。对象在其他对象上调用方法，我们永远不知道事情结果如何。

下面是一个存在此问题的类：

```
public class AccountDetailFrame extends Frame
    implements ActionListener, WindowListener
{
    private TextField display = new TextField(10);
    ...
    public AccountDetailFrame(...) { ... }
    public void actionPerformed(ActionEvent event) {
        String source = (String)event.getActionCommand();
        if (source.equals("project detail")) {
            detail1Display = new DetailFrame();
            detail1Display.setDescription(
                getDetailText() + " " + getProjectionText());
            detail1Display.show();
        }
    }
}

