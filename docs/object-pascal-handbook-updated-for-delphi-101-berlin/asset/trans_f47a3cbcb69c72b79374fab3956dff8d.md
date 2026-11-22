

```pascal
for I := 0 to LoopCount do
  J := Max (I, J);
sw.Stop;
Show ('Max ' + I.ToString +
  ' [' + sw.ElapsedMilliseconds.ToString + '] ');
```

在这段代码中，System.Diagnostics 单元的 TStopwatch 记录是一种结构，用于跟踪 Start（或 StartNew）和 Stop 调用之间经过的时间（或系统滴答数）。

窗体上有两个按钮，都调用这段完全相同的代码，但其中一个按钮在调用点禁用了内联。请注意，你需要使用 Release 配置编译才能看到任何差异（因为内联是一种 Release 优化）。在两千万次迭代（即 LoopCount 常量的值）下，我在我的电脑上得到以下结果：

```
// on Windows (running in a VM)
Max on 200000000 [17]
Max off 20000000 [45]

// on Android (on device)
Max on 200000000 [280]
Max off 20000000 [376]
```

如何解读这些数据？在 Windows 上，内联使执行速度提升了一倍多，而在 Android 上，它使程序快了约 35%。然而，在设备上程序运行要慢得多（慢一个数量级），因此虽然在 Windows 上我们节省了 30 毫秒，但在我的 Android 设备上，这项优化节省了约 100 毫秒。

同一个程序对 Length 函数进行了第二次类似的测试，Length 函数是一种编译器魔法函数，专门修改过以支持内联。同样，内联版本在 Windows 和 Android 上都快得显著：

```
// on Windows (running in a VM)
Length inlined 260000013 [11]
Length not inlined 260000013 [40]

// on Android (on device)
Length inlined 260000013 [401]
Length not inlined 260000013 [474]
```

这是第二个测试循环使用的代码：

```pascal
var
  sw: TStopwatch;
  I, J: Integer;
  sample: string;
begin
  J := 0;
  sample := 'sample string';
  sw := TStopwatch.StartNew;
for I := 0 to LoopCount do
  Inc (J, Length(sample));
  sw.Stop;
  Show ('Length not inlined' + IntToStr (J) +
    ' ' + IntToStr (sw.ElapsedMilliseconds) + ' ');
end;
```

Object Pascal 编译器并未定义可内联函数的大小明确限制，也未列出会阻止内联的特定结构（如 for 或 while 循环、条件语句）清单。然而，由于内联大型函数优势甚微，却可能带来一些实际缺点（例如代码膨胀），因此你应当避免这样做。

一种限制是，方法或函数不能引用在单元实现部分中定义的标识符（如类型、全局变量或函数），因为它们在调用位置不可访问。不过，如果你调用的是一个恰好也被内联的局部函数，编译器会接受你对该例程进行内联的请求。

一个缺点是，内联需要更频繁地重新编译单元，因为当你修改一个内联函数时，每个调用点的代码也都需要重新编译。在单元内部，你可以在调用内联函数之前编写其代码，但最好将它们放在实现部分的开头。

**注意** Object Pascal 使用单遍编译器，因此它无法粘贴尚未编译的函数的代码。

在不同单元之间，你需要显式地将包含内联函数的其他单元添加到 uses 语句中，即使你不直接调用那些方法。假设你的单元 A 调用单元 B 中定义的一个内联函数。如果该函数又调用单元 C 中的另一个内联函数，你的单元 A 也需要引用 C。否则，你会看到编译器警告，指出由于缺少单元引用，该调用未被内联。相关的影响是，当存在循环单元引用（通过其实现部分）时，函数永远不会被内联。

## 函数的高级特性

如果我迄今所涵盖的内容包括与函数相关的核心特性，那么还有几个值得探索的高级功能。不过，如果你在软件开发方面真的是个新手，可能现在想跳过本章剩余部分，直接进入下一章。

### Object Pascal 调用约定

每当你的代码调用函数时，双方需要就参数从调用方传递到被调方的实际方式达成一致，这称为调用约定。通常，函数调用是通过栈内存区域传递参数（并期望返回值）来进行的。然而，参数和返回值放置在栈上的顺序会因编程语言和平台而异，大多数语言都能使用多种不同的调用约定。

很久以前，Delphi 的 32 位版本引入了一种新的参数传递方式，称为“fastcall”：只要可能，最多三个参数可以通过 CPU 寄存器传递，从而使函数调用快得多。Object Pascal 默认使用这种快速调用约定，尽管也可以通过使用 register 关键字来请求。

问题是，这是默认约定，使用它的函数与外部库（如 Win32 中的 Windows API 函数）不兼容。Win32 API 的函数必须使用 stdcall（标准调用）调用约定来声明，这是 Win16 API 的原始 Pascal 调用约定与 C 语言的 cdecl 调用约定的混合体。Object Pascal 支持所有这些调用约定，但除非你需要调用用不同语言编写的库（如系统库），否则你很少会使用不同于默认值的约定。

你需要偏离默认快速调用约定的典型情况是，当你需要调用平台的原生 API 时，这取决于操作系统，需要不同的调用约定。即使是 Win64 也与 Win32 使用不同的模型，因此 Object Pascal 支持许多不同的选项，这里不再详细说明。相反，移动操作系统倾向于公开类，而不是原生函数，尽管即使在那种场景下，也必须考虑遵守给定调用约定的问题。

### 过程类型

Object Pascal 的另一个独特特性是存在过程类型。这确实是一个高级语言主题，只有少数程序员会经常使用。不过，由于我们将在后续章节中讨论相关主题（具体来说，是方法指针，这是环境用于定义事件处理程序的一种技术，以及匿名方法），因此值得在这里快速了解一下。

在 Object Pascal 中（但在更传统的 Pascal 语言中不存在），有过程类型的概念（类似于 C 语言中的函数指针概念——C# 和 Java 等语言已放弃这种概念，因为它与全局函数相关联）。

过程类型的声明指示参数列表，以及在函数的情况下，返回类型。例如，你可以使用以下代码声明一个新的过程类型，其中包含按引用传递的 Integer 参数：

```pascal
type
  TIntProc = procedure (var Num: Integer);
```

这种过程类型与任何具有完全相同参数（或使用 C 术语说，相同的函数签名）的例程兼容。以下是一个兼容例程的示例：

```pascal
procedure DoubleTheValue (var value: Integer);
begin
  Value := value * 2;
end;
```

过程类型可用于两种不同的目的：你可以声明过程类型的变量，或者将过程类型（即函数指针）作为参数传递给另一个例程。鉴于前面的类型和过程声明，你可以编写以下代码：

```pascal
var
  IP: TIntProc;
  X: Integer;
begin
  IP := DoubleTheValue;
  X := 5;
  IP (X);
end;
```

这段代码与以下更短的版本效果相同：

```pascal
var
  X: Integer;
begin
  X := 5;
  DoubleTheValue (X);
end;
```

第一个版本显然更复杂，那么我们为什么以及何时应该使用它？有些情况下，能够决定调用哪个函数并稍后实际调用它会非常强大。可以构建一个复杂的示例来展示这一点

