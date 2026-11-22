
```
MyRec.Init(10);
MyRec.SetValue ('hello');
Show (MyRec.ToString);
```

如你所料，输出将是：

```
hello [A]: 10
```

现在，如果你想使用记录所在代码中的字段，就像上面的代码片段中那样：

```
MyRec.Value := 20;
```

这段代码实际上可以编译并运行，这可能令人惊讶，因为我们在 private 部分声明了该字段，因此只有记录方法可以访问它。事实是，在 Object Pascal 中，private 访问说明符实际上仅在不同单元之间启用，因此该行在不同单元中不合法，但在最初定义数据类型的单元中可以使用。正如我们将看到的，这对于类也是如此。

## Self：记录背后的魔力

假设你有两个记录，例如同一记录类型的 myrec1 和 myrec2。当你调用一个方法并执行其代码时，该方法如何知道它应该处理哪个记录副本？幕后，当你定义一个方法时，编译器会向其添加一个隐藏参数，即对你应用该方法的记录的引用。

换句话说，上面的方法调用会被编译器转换为类似如下的内容：

```
// you write
MyRec.SetValue ('hello');
// the compiler generates
SetValue (@MyRec, 'hello');
```

在这段伪代码中，@ 是取地址运算符，用于获取记录实例的内存位置。

> note 再次说明，取地址运算符将在本章末尾的（高级）部分“指针是什么？”中简要介绍。

这就是调用代码的转换方式，但实际方法调用如何引用和使用这个隐藏参数呢？通过隐式使用一个名为 self 的特殊关键字。因此，方法的代码可以写成：

```
procedure TMyRecord.SetValue (NewString: string);
```

```
pascal
begin
  Self.Name := NewString;
end;
```

虽然这段代码可以编译，但显式使用 self 很少有意义，除非你需要将记录作为一个整体来引用，例如将记录作为参数传递给另一个函数。这在类中更为常见，类的方法具有完全相同的隐藏参数和相同的 self 关键字。

使用显式 self 参数可以使代码更易读（即使不是必须的）的一种情况是，当你操作同一类型的第二个数据结构时，例如测试另一个实例中的值：

```
pascal
function TMyRecord.IsSameName (ARecord: TMyRecord): Boolean;
begin
  Result := (Self.Name = ARecord.Name);
end;
```

> **note** 在 C++ 和 Java 中，这个“隐藏”的 self 参数称为 this，但在 Objective-C（以及 Object Pascal 中，当然）中称为 self。

### 记录和构造函数

当你将记录类型的变量（或记录实例）定义为全局变量时，其字段会被初始化，但当你在栈上定义一个（作为函数或过程的局部变量）时，则不会。因此，如果你编写如下代码（也是 RecordMethods 项目的一部分）：

```
pascal
var
  MyRec: TMyRecord;
begin
  Show (MyRec.ToString);
```

其输出或多或少是随机的。虽然字符串被初始化为空字符串，但字符字段和整数字段将包含给定内存位置上碰巧存在的数据（这与栈上字符或整数变量的一般情况相同）。通常，你会根据实际的编译或执行得到不同的输出，例如：

1637580

这就是为什么在使用记录（以及大多数其他变量）之前对其进行初始化很重要，以避免读取不合理数据的风险，这甚至可能导致应用程序崩溃。

记录支持一种称为构造函数的特殊方法类型，你可以使用它来初始化记录数据。与其他方法不同，构造函数也可以应用于记录类型以定义新实例（但它们仍然可以应用于现有实例）。

向记录添加构造函数的方法如下：

```
type TMYNewRecord = record
 private
 public
 constructor Create (NewString: string);
 function ToString: string;
 ...
```

构造函数是带有以下代码的方法：

```
constructor TMYNewRecord.Create (NewString: string);
 begin
 Name := NewString;
 Init (0);
 end;
```

现在你可以使用以下两种编码风格之一来初始化记录：

```
var MyRec, MyRec2: TMYNewRecord;
 begin
 MyRec := TMYNewRecord.Create ('MySelf'); // class-like
 MyRec2.Create ('MySelf'); // direct call
```

请注意，记录构造函数必须有参数：如果你尝试使用 Create()，你将收到错误消息“记录类型不允许无参数构造函数”。

> **note** 根据文档，记录的无参数构造函数定义保留给系统（系统有自己的方式来初始化某些记录字段，例如字符串和接口）。这就是为什么任何用户定义的构造函数必须至少有一个参数。当然，你也可以有多个重载构造函数或多个名称不同的构造函数。我将在讨论类的构造函数时更详细地介绍这一点。

## 运算符获得新领域

与记录相关的另一个 Object Pascal 语言特性是运算符重载；即，能够为你的数据类型定义标准操作（加法、乘法、比较等）的自定义实现。其思路是，你可以实现一个加法运算符（一个特殊的 Add 方法），然后使用 + 符号来调用它。要定义运算符，你使用 class operator 关键字组合。

> note 通过重用现有保留字，语言设计师设法对现有代码没有任何影响。他们最近在 strict private、class operator 和 class var 等关键字组合中经常这样做。

这里的 _类_ 术语与类方法相关，这是一个我们将在后面（第 12 章）详细探讨的概念。在 directive 之后，你写运算符的名称，例如 Add：

```
type
  TPointRecord = record
  public
    class operator Add (
      a, b: TPointRecord): TPointRecord;
```

运算符 Add 随后使用 + 符号调用，如你所料：

```
var
  a, b, c: TPointRecord;
begin
  ...
  c := a + b;
```

那么可用的运算符有哪些？基本上是语言的整个运算符集，因为你不能定义全新的语言运算符：

- **强制转换运算符**：Implicit 和 Explicit
- **一元运算符**：Positive, Negative, Inc, Dec, LogicalNot, BitwiseNot, Trunc, 和 Round
- **比较运算符**：Equal, NotEqual, GreaterThan, GreaterThanOrEqual, LessThan, 和 LessThanOrEqual
- **二元运算符**：Add, Subtract, Multiply, Divide, IntDivide, Modulus, ShiftLeft, ShiftRight, LogicalAnd, LogicalXor, BitwiseAnd, BitwiseOr, 和 BitwiseXor.

在调用运算符的代码中，你不使用这些名称，而是使用相应的符号。你仅在定义中使用这些特殊名称，并加上 class operator 前缀以避免任何命名冲突。例如，你可以有一个带有 Add 方法的记录，并为其添加一个 Add 运算符。

定义这些运算符时，你需要拼写出参数，并且运算符仅应用于完全匹配的参数。要添加两个不同类型的值，你需要指定两个不同的 Add 操作，因为每个操作数可能是表达式的第一个或第二个条目。事实上，运算符的定义不提供自动交换性。此外，你必须非常精确地指示类型，因为不应用自动类型转换。很多时候，这意味着要重载重载的运算符并提供具有不同参数类型的多个版本。

另一个需要注意的重要因素是，有两个特殊运算符可用于数据转换，即 `Implicit` 和 `Explicit`。第一个用于定义隐式类型转换（或静默转换），这应该是完美的且无损的。第二个 `Explicit` 只能通过将一种类型的变量显式转换为另一种给定类型来调用。这两个运算符共同定义了允许转换到和从给定数据类型的转换。

请注意，`Implicit` 和 `Explicit` 运算符都可以根据函数返回类型进行重载，这对于重载方法来说通常是不可能的。事实上，在类型转换的情况下，编译器知道预期的结果类型，并可以确定应应用哪个类型转换操作。作为示例，我编写了 `operatorsOver` 应用程序项目，该项目定义了一个带有几个运算符的记录：

```
type
  TPointRecord = record
    private
      x, y: Integer;
    public
      procedure SetValue (x1, y1: Integer);
      class operator Add (a, b: TPointRecord): TPointRecord;
      class operator Explicit (a: TPointRecord): string;
      class operator Implicit (x1: Integer): TPointRecord;
  end;
```

以下是记录方法的实现：

```
class operator TPointRecord.Add(
  a, b: TPointRecord): TPointRecord;
begin
  Result.x := a.x + b.x;
  Result.y := a.y + b.y;
end;

class operator TPointRecord.Explicit(
  a: TPointRecord): string;
begin
  Result := Format('(%d:%d)', [a.x, a.y]);
end;

class operator TPointRecord.Implicit(
  x1: Integer): TPointRecord;
begin
  Result.x := x1;
  Result.y := 10;
end;
```

使用这样的记录非常简单，你可以编写如下代码：

```
procedure TForm1.Button1Click(Sender: TObject);
var
  a, b, c: TPointRecord;
begin
  a.SetValue(10, 10);
