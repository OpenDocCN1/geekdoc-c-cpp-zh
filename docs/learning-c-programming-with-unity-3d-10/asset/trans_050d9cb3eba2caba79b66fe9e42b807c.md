
在它们被赋值之前全部命名。一旦顺序被打乱，我们就无法告诉函数我们希望数据进入参数列表中不同插槽的意图。例如，请考虑以下两条语句：

```csharp
CreateACube("bob", new Vector3(10,0,0));
CreateACube("henry", position: new Vector3(2.0f, 0,0));
CreateACube(position: new Vector3(1.0f, 0, 0), "jack" );
```

在第一条语句中，我们创建了一个名为 bob 的立方体，与之前一样；我们没有在第二个参数中使用名称。当我们创建 henry 时，我们没有在第一个参数中使用名称（该位置期望字符串）。由于顺序已保留，这工作正常。但是，如果我们将 position: 作为第一个参数，然后使用 "jack" 将字符串分配给乱序位置，我们会得到以下错误：

```
Assets/OptionalParameters.cs(38,45): error CS1738: Named arguments must appear after the positional arguments.
```

基本上，未命名参数的位置或顺序必须与函数的签名对齐。之后，名称可以用于列表中任何剩余的参数。

## 7.7.4 结合所学内容

我们已经了解了 out 和 ref 参数，现在也介绍了与参数和函数相关的可选参数和命名参数。我们应该了解它们应如何一起使用。

如果我们编写 out、ref 和一些可选参数的奇怪组合，可能会得到类似以下的内容：

```csharp
public void Variations(ref float a, out float b, float c = 10.0f, float d = 11.0f)
{
    b = c/a;
    a = c/d;
}
```

关于这一点有几条重要说明：首先是 ref 不能有默认值。它可能看起来像下面这样：

```csharp
public void bad(ref int a = 1)
{
    Debug.Log ("test: " + a);
}
```

导致此错误的逻辑非常简单。ref 是一个保留关键字，用于告诉参数它将占据另一个已存在变量的位置。这意味着参数列表中的值不能被定义为 ref，因为 ref 告诉该值必须修改函数外部已存在的内容。

```
Assets/OptionalParameters.cs(31,40): error CS1741: Cannot specify a default value for the 'ref' parameter.
```

## 7.7.5 所学内容总结

我们有很多选择。到这一点为止，在函数的参数列表中你可能遇到的、会感到惊讶的东西已经很少了。保持代码可控在很大程度上取决于你的判断和团队的决策。制定标准可能包含使用命名参数或可选参数，也可能不包含，这些参数并不太常见。

可选参数当然很巧妙，当正确使用时，它们可读且易于理解。无论这些类型的参数是否出现在你的代码中，生活都可以继续。毫无疑问，没有它们你也能做任何事情。

可选参数消除了编写额外重载函数的必要性，从而节省了一些时间。这可能最适合于跨越大量代码行的较长函数。在这些情况下，重复的代码块更容易出错。

每当你需要再次编写代码时，就是另一个让 bug 潜入的机会。重载函数（一个版本可用而另一个版本不可用）可能会导致漫长的夜晚，去查找正在调用哪个版本以及为什么它坏了。

即使在修复 bug 时，我们也学会了如何编写更好的代码。通常让其他人检查你的工作是一种良好的做法，可以让你与团队其他成员保持一致。代码审查是大公司的常见做法，尤其是在高知名度项目中，一个小 bug 可能会引起大问题。

## 7.8 委托函数

委托就像一个数据类型；就像 `int` 和 `double` 都是数字类型一样，委托是一种函数类型。委托的想法有点奇怪。到目前为止，我们一直将函数视为处理数据的结构。

委托允许我们在变量中使用函数。如果你能将变量分配给函数，你就可以像使用数据一样使用它。这意味着可以通过参数或赋值将其在函数、结构体或类之间传递。

### 7.8.1 委托

C# 能够完成的一个巧妙技巧是将函数存储到变量中，就像它是数据一样。这样做有一些规则。第一个重要步骤是确保你存储函数的变量的签名与你即将委托的函数的签名匹配。

### 7.8.1.1 基本示例

从 Delegates 项目开始，我们将查看 `DelegateFunctions.cs` 类。首先我们需要编写一个新的委托函数，它是任何要委托的函数的一种模板签名。在代码中看到比解释更容易。在类级别，添加以下代码语句：

```csharp
Example : MonoBehaviour {
    //we declared a new delegate called MyDelegate
    delegate void MyDelegate();

    void Start () {

    }

    void Update () {

    }
}
```

我们已经定义了一个委托，这很简单；但如果你看签名，里面没有太多内容。我们定义了返回类型为 `void` 的 `MyDelegate()`，并在括号中没有分配任何参数。

不过，我们将以此作为基本示例，稍后再看更复杂的委托。

现在我们已经定义了一个委托，需要编写一些与签名匹配的函数。

```csharp
delegate void MyDelegate();

void FirstDelegate()
{
    Debug.Log("First delegate called");
}

void SecondDelegate()
{
    Debug.Log("Second delegate called");
}
```

重要的是，任何将与 MyDelegate() 一起使用的函数都必须具有匹配的签名。如果不匹配，你会在代码编译前收到错误。要使用委托，你需要像创建类对象一样创建该函数的一个实例。

```csharp
void Start ()
{
    MyDelegate del = new MyDelegate(FirstDelegate);
}
```

查看添加到 Start () 的语句，你应该注意几件事。MyDelegate 是我们在类作用域中定义的委托的名称。这不仅定义了我们要匹配的签名，还定义了我们要使用的委托的标识符。要创建该委托的实例，我们使用它的名称。

随后是一个像任何其他变量一样定义的标识符。在这里，我们使用短标识符 del 来标识 MyDelegate 函数。随后是一个赋值。我们使用 new 关键字创建委托函数 MyDelegate() 的一个实例，但随后在一组括号中添加了一个参数。

我们编写了两个具有匹配签名的函数：FirstDelegate() 和 SecondDelegate()。选择 FirstDelegate() 并将其名称添加到委托参数中。这有点奇怪，但这是委托中括号的重载用法。赋值之后，del 现在是一个 FirstDelegate()。要使用它，只需添加以下语句：

```csharp
void Start ()
{
    MyDelegate del = new MyDelegate(FirstDelegate);
    del();
}
```

当计算机运行 del() 时，我们会在控制台中看到 "First delegate called"。现在来看有趣的部分。

```csharp
void Start ()
{
    MyDelegate del = new MyDelegate(FirstDelegate);
    del();
    del = SecondDelegate;//del is reassigned!
    del();
}
```

我们可以给 del 一个新的赋值。为此，我们添加 del = SecondDelegate; 来更改分配给委托 del 的函数。当再次使用 del() 时，我们会在 Unity 3D 的控制台中看到 "Second delegate called"。

### 7.8.2 委托签名

现在来看一个更有趣的示例。让我们添加一个具有更有趣签名的委托。

```csharp
delegate int MyDelegate(int a, int b);
public int FirstDelegate(int a, int b)
{
    return a + b;
}
public int SecondDelegate(int a, int b)
{
    return a - b;
}
```
