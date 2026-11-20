
从“搜索”菜单中选择“在文件中查找”。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_467_0.png)

在“查找”字段中输入 Awake。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_467_1.png)

“搜索结果”面板显示了项目中 Awake 出现的多个位置。可以使用此功能查找项目中可能想要查看代码的特定位置。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_467_2.png)

双击“搜索结果”行将打开并将光标跳转到找到单词的位置。保持“搜索结果”面板打开可让你跳转到 Awake 的每个实例。此操作允许你阅读单词出现的每一行代码。

我们还可以将一个单词更改为另一个单词。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_468_0.png)

“在文件中替换”功能允许你查找单词的所有实例，然后用另一个单词替换该单词。如果项目中到处都使用了 Debug.Log()，并且想要将该函数替换为 print()，则可以使用此功能。

### 7.3.2 文字处理器

你可能会倾向于使用自己已经熟悉的东西，比如 Microsoft Word，或者如果你喜欢开源软件，也许是 Open Office。很抱歉，这两款应用程序在编写软件方面都帮不上什么忙。

Word 和许多其他文字处理器不使用编译器能理解的那种文本。如果你在 MonoDevelop 中打开 Word 文档，可能无法识别自己的工作。这是因为用于设置字体、颜色和段落的所有格式现在都被编译器读取。而编译器对粗体或斜体格式一无所知，很容易混淆。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_468_1.png)

程序员在阅读和编写代码方面遵循完全不同的审美，到读完本书时，你应该能够在某种程度上体会到这一点。

### 7.3.3 Mono 历史

Mono 是一款开源、免费使用的软件。Mono 是 .NET Framework 的一个实现。Microsoft 将其针对 C# 语言的 .NET Framework 基于欧洲标准信息和通信系统协会 (ECMA)。与大多数欧洲缩写一样，这些字母与其所代表的含义无关。

Mono 编译器最初由 Miguel de Icaza、Ravi Pratap、Martin Baulig 和 Raja Harinath 开发。该编译器还有许多其他贡献者帮助改进和标准化其内部工作原理。每年都会不断添加许多改进。

为保持跨平台兼容性，Unity 3D 使用 Mono 4.0.1，尽管这是最近才添加的。正是这种广泛的平台兼容性使 Unity 3D 能够支持几乎所有形式的分发，包括浏览器、手机和最常见的 PC 操作系统。

另一种常用的框架是 Oracle Systems 的 Java。Java 有多种不同的形式，并支持许多不同的设备，包括 Blu-ray 播放器和其他更具体的嵌入式系统。由于 Apple 的严格平台要求，Java 在很大程度上被禁止在 iOS 上使用。由于这一限制，C# 是开发移动游戏的更好选择。如果你打算为 iOS 编写程序，则需要学习 Objective-C，但那样你就会被困在一个平台上。

编写代码后，编译器会解释代码并将其转换为机器可读的语言。编译器首先将人类可读的代码解析或转换为一种称为中间语言的计算机可读格式。

解析代码时，会对其进行错误和语法扫描。通过此步骤后，会应用各种优化。在此转换过程中，会省略多余的注释、不可达代码和未使用的变量。最后，生成中间语言，然后将其转换为特定于中央处理器 (CPU) 和操作系统的机器代码。

在 Unity 3D 中，C# 编译器最终会构建一个在游戏开始前才编译的文件。此库的工作方式类似于你在自己的 C# 代码中包含的库。因为为 Unity 3D 编写的代码基于 MonoBehaviour，Unity 3D 能够与你的游戏建立连接。

我们编写的代码能够编译到不同平台，因为它是在游戏开始前才编译的。多亏了 .NET 技术和 Mono，从你的代码到机器代码的转换可以在需要时进行，无需任何修改。

你可能已经习惯了这样一个事实：一个操作系统通常无法运行为另一个操作系统构建的应用程序。例如，你无法在 PC 上原生运行为 Android 构建的应用程序。更困难的是完全模拟另一种 CPU 架构。这是因为编译器生成的二进制可执行文件需要知道要将你的语言转换成什么。

## 7.4 函数重载

在编程意义上，重载是指使用相同的函数名但不同的参数值。到目前为止，函数一旦编写就只有一个用途。这与我们传递给它们的参数最直接相关。例如，请考虑以下内容。

### 7.4.1 更深入地了解函数

如果我们暂时考虑以下代码，看起来我们正在尝试编写一个函数，该函数返回传入参数的数值的一半。

```
int a = 8;
float b = 7;
int HalfInt(int a)
{
   return a/2;
}
float HalfFloat(float a)
{
   return a/2.0f;
}
```

函数 HalfInt() 接受一个 int 并返回该 int 值除以 2 的结果。HalfFloat() 接受一个 float 值并返回一个 float，其值为传入参数的一半。

如果我们想为两者使用相同的函数名呢？这肯定会让记住函数名变得容易得多。函数名 HalfValue() 比记住 HalfInt()、HalfFloat()、HalfDouble() 以及我们可能想要除以二的任何其他函数要容易得多。我们实际上可以使用函数重载非常轻松地做到这一点。

### 7.4.1.1 基本示例

我们将从 FunctionOverloading 项目开始。

```
int a = 8;
float b = 7f;
//first version of a function
int HalfValue(int a)
{
return a/2;
}
//second version of a function
float HalfValue(float a)
{
return a/2.0f;
}
```

这段代码可能看起来有点别扭，因为我们了解到，一旦标识符被使用，就不能再用于不同的目的。在 C# 中，我们可以对函数这样做。这是极少数允许这样做的地方之一。更奇怪的是，如果需要，我们可以返回相同的值。

```
int a = 8;
float b = 7;
int HalfValue(int a)
{
return a/2;
}
int HalfValue(float a)
{
return (int)a/2;
}
```

在这种情况下，两个版本在返回类型和名称上都匹配。这里的关键区别是参数类型，让我们来看看。

```
int a = 8;
float b = 7;
int HalfValue(int a)
{
return a/2;
}
int HalfValue(int a)//oops?
{
return a * 0.5;
}
```

### 7.4.2 函数签名

这里，我们写了两次相同的函数，但这次会收到函数已定义的错误。事实上，是的，它之前已经定义过一次。函数不仅由其标识符定义，还由其参数定义。函数名及其参数列表合称为签名。

返回类型不是函数签名的一部分。以下代码片段最能说明这一点。

```
int RetVal()
{
    return 1;
}
float RetVal()
{
    return 1.0f;
}
void Start ()
{
    int a = RetVal();
    float b = RetVal();
}
```

不幸的是，C# 不够智能，无法理解我们在这里要求的是两个不同函数中的一个。因为在查看函数签名时不包括返回类型，所以这两个函数在 C# 看来是相同的。上面的代码片段会导致错误。

### 7.4.3 不同的签名

到目前为止，我们在上面的所有示例中都使用了单个参数。情况不一定如此。我们可以使用所需的任意多个不同参数。

```
public static int Reloaded()
{
    return 1;
}
public static int Reloaded(int a)
{
    return 1 + a;
}
public static float Reloaded(int a, float b)
{
    return a/b;
}
void Start ()
{
    int a = Reloaded();
    int b = Reloaded(3);
    float c = Reloaded(2, 2.0f);
    print(a); //prints 1
    print(b); //prints 4
    print(c); //prints 1.5
}
```

上面的代码在函数 Reloaded() 的第一个版本中不使用参数；接着是一个单独的 int，然后我们使用一个 int 和一个 float。然而，这三个版本都有返回值。我们能对 ref 和 out 也做同样的操作吗？让我们将以下代码添加到上述函数的版本中，看看接下来会发生什么。
