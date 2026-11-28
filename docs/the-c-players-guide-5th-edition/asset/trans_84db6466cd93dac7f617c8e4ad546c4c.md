

class Rectangle
{
    private float _width;
    private float _height;
    private float _area;

    public Rectangle(float width, float height)
    {
        _width = width;
        _height = height;
        _area = _width * _height;
    }

    public float GetWidth() => _width;
    public float GetHeight() => _height;
    public float GetArea() => _area;

    public void SetWidth(float value)
    {
        _width = value;
        _area = _width * _height;
    }

    public void SetHeight(float value)
    {
        _height = value;
        _area = _width * _height;
    }
}

有了这些更改，如果我们想要创建一个矩形并更改其大小，我们使用新方法，而不是直接访问其字段：

```
Rectangle rectangle = new Rectangle(2, 3);
rectangle.SetWidth(3);
Console.WriteLine(rectangle.GetArea());
```

信息隐藏允许对象保护其数据。每个对象都是自己的守门员。如果另一个对象想要查看对象的状态或更改其状态，它必须通过调用 getter 或 setter 方法来请求该信息，而不是直接进入并获取它。这样，对象可以对其数据强制执行规则，正如我们在这里看到的关于矩形面积的规则。

如上所述，信息隐藏的代价是代码复杂度大幅增加——语句 **rectangle.SetWidth(3);** 比 **rectangle._width = 3;** 更难理解。即使这是故事的结尾，信息隐藏的好处也将超过增加的复杂性成本。但这并不是故事的结尾；我们将在 Level 20 中看到一种更好的方法来做这种事情。这个解决方案只是临时的。

如果你没有任何规则需要强制执行呢？那么使用公共字段可以吗？信息隐藏的原则几乎总是会防止比它造成的更多痛苦。即使你现在没有任何规则需要强制执行，它们通常也会随着程序的增长而出现，而且通常需要强制执行的规则比乍一看的要多。例如，我们的 **Rectangle** 类应该允许负宽度和高度吗？可以说，不应该允许，我们的 setter 方法应该检查这一点。但这是一条准则，而且有（罕见的！）例外。

## 默认可访问性级别是 private

虽然我们有意在所有类成员上都加上了 `public` 或 `private`，但这并非严格必要。我们可以完全不加。如果你不指定可访问性级别，类的成员将是 private。

在大多数情况下，我建议你不要省略可访问性级别；始终在每个类成员上加上 `public` 或 `private`（或我们稍后将学习的其他级别之一）。这迫使你思考成员应该有多可访问。这个练习值得花时间。

## 何时使用 private 和 public

两条经验法则为我们提供了关于是否将事物设为 private 或 public 的线索。

第一条，我们之前提到过，是类应该保护其数据。字段几乎总是应该是 `private`。有例外，但这些例外很少。

第二条是，事物应该尽可能不可访问，同时允许类在系统中履行其角色。例如，你可以说我们最新的 `Rectangle` 类定义中的 getter 和 setter 是表示矩形工作的一部分。因此，将它们中的每一个设为 `public` 是合理的。但有三次，我们有一行代码看起来像 `_area = _width * _height;`。我们可以创建一个名为 `UpdateArea()` 的方法来包含此逻辑，然后在三个不同的位置调用它（构造函数、`SetWidth` 和 `SetHeight`）。`UpdateArea` 应该是 private 还是 public？更新面积不是外部世界应该特别请求的事情。这是我们创建 `Rectangle` 类的细节。由于外部世界不需要这样做，这个新方法最好设为 private 方法。

有时，你会搞错可访问性级别。这是软件开发的一部分。幸运的是，你以后可以更改它。但将 private 的东西改为 public 比反过来更容易。外部世界可能已经在使用最初设为 public 的东西，而你将不得不消除那些使用。

## 可访问性级别作为准则，而非法律

当你将某物设为 `private` 时，这并不意味着外部世界没有任何可能的方法来使用代码。这只是意味着编译器被征召来帮助确保原本打算隐藏的东西不会被意外使用。当你尝试滥用 private 成员时，它会创建编译器错误。但是，有办法绕过这一点；足够有创意和鲁莽的人可以规避编译器提供的保护。（Level 47 中简要描述的反射就是一种这样的方式。）它会确保你不会意外地自讨苦吃，但无法阻止你故意这样做。

## 抽象

当遵循封装和信息隐藏的原则时，会发生神奇的事情。类的内部工作对外部世界不可见。这就像手机的内部：只要手机的按钮和屏幕工作正常，我们就不关心内部电路如何工作。人体也是如此。我们不需要知道神经和肌腱如何连接，只要一切正常工作即可。

通过封装提供的清晰边界以及通过信息隐藏保密的内部工作，这些内部工作可以完全改变，而不会对外部世界产生任何可见影响。这种能力被称为抽象，是面向对象编程的第三个基本原则：

### 面向对象原则 #3：抽象—外部世界不需要知道每个对象或类的内部工作，可以将其视为抽象概念。抽象允许内部工作在不影响外部世界的情况下发生变化。

这并不意味着你不能探查内部工作原理。好奇的心灵总会这样做。但是，如果一个类通过其公共成员正确地完成了它宣传的工作，你就可以把它的工作细节抛在脑后。在处理类内部时，它还能提供与外部世界的隔离。你可以更改任何不影响公共边界的内容，程序的其余部分不会受到影响。你可以更换手机电池或在人体心脏中放置人工瓣膜，外部世界不会受到影响。抽象对于将大问题分解为小问题至关重要，因为你可以独立地处理每个部分。你不需要记住整个程序的每个方面如何工作才能做任何事情。一旦创建了一个类，你就可以不再担心它的细节，并将其作为一个整体来使用。

让我们用一个例子来说明。我们 Rectangle 类的早期版本有一个用于矩形面积的字段，每当宽度或高度更改时都会更新它。但我们可以更改此逻辑，按需计算面积并舍弃该字段，而不会影响程序的其余部分：

```
class Rectangle
{
    private float _width;
    private float _height;

    public Rectangle(float width, float height)
    {
        _width = width;
        _height = height;
    }

    public float GetWidth() => _width;
    public float GetHeight() => _height;
    public float GetArea() => _width * _height;

    public void SetWidth(float value) => _width = value;
    public void SetHeight(float value) => _height = value;
}
```

_area 字段已不存在，SetWidth、SetHeight 和构造函数不再计算面积。相反，当有人通过 GetArea 请求面积时，会按需计算。外部世界对此更改一无所知。他们过去通过 GetArea 获取矩形面积，现在仍然如此。

抽象是构建大型程序的重要成分。它让你一次制作程序的一个部分，而无需在过程中记住每个细节。

## 类型可访问性级别和 internal 修饰符

你可以（而且通常应该）在定义的类型上放置可访问性级别：

