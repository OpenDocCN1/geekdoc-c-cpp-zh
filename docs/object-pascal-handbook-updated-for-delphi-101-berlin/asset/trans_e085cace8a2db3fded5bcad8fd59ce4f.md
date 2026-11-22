

**注意** TObject 类的两个特殊方法 AfterConstruction 和 BeforeDestruction 也会出现类似情况，它们是为 C++ 兼容性引入的伪构造函数和伪析构函数（但在 Object Pascal 中很少使用）。与普通构造函数和析构函数的情况类似，如果在 AfterConstruction 中引发异常，则会调用 BeforeDestruction（当然也会调用普通析构函数）。

请注意，使用启用 ARC 的 Object Pascal 编译器时，不需要使用 finally 块，因为在这种情况下对象内存的释放是自动的，我将在第 13 章中详细说明。鉴于我经常目睹在析构函数中正确释放对象时出现错误，让我通过一个实际演示进一步澄清这个问题，展示问题所在……以及实际修复方法。假设你有一个包含字符串列表的类，并编写以下代码来创建和销毁该类（constructorExcept 代码的一部分）：

```pascal
type
  TObjectWithList = class
  private
    FStringList: TStringList;
  public
    constructor Create(Value: Integer);
    destructor Destroy; override;
  end;

constructor TObjectWithList.Create(Value: Integer);
begin
  if Value < 0 then
    raise Exception.Create('Negative value not allowed');
  FStringList := TStringList.Create;
  FStringList.Add('one');
end;

destructor TObjectWithList.Destroy;
begin
  FStringList.Clear;
  FStringList.Free;
  inherited;
end;
```

乍一看，代码似乎是正确的。构造函数正在分配子对象，而析构函数正在正确释放它（在使用非 ARC 启用的 Object Pascal 编译器时这是必需的）。此外，调用代码的编写方式是：如果在构造函数之后引发异常，则会调用 Free 方法，但如果异常发生在构造函数中，则什么都不会发生：

```pascal
var
  Obj: TObjectWithList;
begin
  Obj := TObjectWithList.Create(-10);
  try
    // do something
  finally
    Show('Freeing object');
    Obj.Free;
  end;
end;
```

那么这行得通吗？绝对不行！当调用此代码时，会在构造函数中引发异常，此时还未创建字符串列表，系统会立即调用析构函数，析构函数尝试清除不存在的列表，从而引发访问违例或类似错误。

为什么会发生这种情况？同样，如果你颠倒构造函数中的顺序（先创建字符串列表，稍后引发异常），一切都能正常工作，因为析构函数确实需要释放字符串列表。但这不是真正的修复，只是一种权宜之计。你应始终考虑保护析构函数的代码，使其绝不假设构造函数已完全执行。这是一个示例：

```pascal
destructor TObjectWithList.Destroy;
begin
  if Assigned(FStringList) then
  begin
    FStringList.Clear;
    FStringList.Free;
  end;
  inherited;
end;
```

## 高级异常

> 这是本书中你初次阅读时可能希望跳过的章节之一，因为内容可能过于复杂。除非你已经对该语言有很好的了解，否则我建议跳到下一章。

在本章的最后部分，我将介绍一些与异常处理相关的更高级主题。我将介绍嵌套异常（RaiseOuterException）和拦截类的异常（RaisingException）。这些功能不是 Object Pascal 语言早期版本的一部分，为系统增加了强大的功能。

## 嵌套异常和 InnerException 机制

如果在异常处理程序中引发异常会发生什么？传统的回答是新异常将替换现有异常，因此常见的做法是至少合并错误消息，编写如下代码（不包含任何实际操作，仅显示与异常相关的语句）：

```pascal
procedure TFormExceptions.ClassicRaise;
begin
  try
    // do something...
    raise Exception.Create('Hello ');
  except on E: Exception do
    // try some fix...
    raise Exception.Create('Another: ' + E.Message);
  end;
end;
```

此代码是 AdvancedExcept 应用程序项目的一部分。在调用该方法并处理异常时，你将看到一个带有合并消息的单个异常：

```pascal
procedure TFormExceptions.btnTraditionalClick(
  Sender: TObject);
begin
  try
    ClassicRaise;
  except on E: Exception do
    Show('Message: ' + E.Message);
  end;
end;
```

（相当明显的）输出是：
Message: Another: Hello

现在 Object Pascal 提供了系统级的嵌套异常支持。在异常处理程序中，你可以创建并引发新异常，同时保持当前异常对象存活，并将其连接到新异常。为了实现这一点，Exception 类具有一个 InnerException 属性，用于引用前一个异常，以及一个 BaseException 属性，用于访问一系列中的第一个异常，因为异常嵌套可以是递归的。以下是与嵌套异常管理相关的 Exception 类元素：

```pascal
type
  Exception = class(TObject)
  private
    FAcquireInnerException: Boolean;
    FInnerException: Exception;
  protected
    procedure SetInnerException;
  public
    function GetBaseException: Exception; virtual;
    property BaseException: Exception read GetBaseException;
    property InnerException: Exception read FInnerException;
    class procedure RaiseOuterException(E: Exception); static;
    class procedure ThrowOuterException(E: Exception); static;
  end;
```

**注意** 静态类方法是类方法的一种特殊形式。此语言特性将在第 12 章中解释。

从用户角度来看，要在保留现有异常的同时引发异常，应调用 RaiseOuterException 类方法（或完全相同的 ThrowOuterException，后者使用面向 C++ 的命名）。处理此类异常时，可以使用新属性来访问更多信息。请注意，如基于源代码的文档所示，你只能在异常处理程序中调用 RaiseOuterException：

> 使用此函数可以在异常处理程序中引发异常实例，并希望“获取”活动异常并将其链接到新异常并保留上下文。这将导致 FInnerException 字段设置为当前正在使用的异常。
>
> 你只能在 except 块中调用此过程，且该新异常预期将在其他地方处理。

如需实际示例，可以参考 AdvancedExcept 应用程序项目。在此示例中，我添加了一种以新方式引发嵌套异常的方法（与前面列出的 ClassicRaise 方法相比）：

```pascal
procedure TFormExceptions.MethodWithNestedException;
begin
  try
    raise Exception.Create('Hello');
  except
    Exception.RaiseOuterException(
      Exception.Create('Another'));
  end;
end;
```

现在在处理此外部异常的处理程序中，我们可以访问两个异常对象（并尝试查看调用新 ToString 方法的效果）：

```pascal
try
  MethodWithNestedException;
except
  on E: Exception do
  begin
    Show('Message: ' + E.Message);
    Show('ToString: ' + E.ToString);
    if Assigned(E.BaseException) then
      Show('BaseException Message: ' +
        E.BaseException.Message);
    if Assigned(E.InnerException) then
      Show('InnerException Message: ' +
        E.InnerException.Message);
  end;
end;
```

此调用的输出如下：

```
Message: Another
ToString: Another
Hello
BaseException Message: Hello
InnerException Message: Hello
```

有两个需要注意的相关要点。首先，在单个嵌套异常的情况下，BaseException 属性和 InnerException 属性都引用同一个异常对象，即原始异常。其次，虽然新异常的消息仅包含实际消息，但通过调用 ToString，你可以访问所有嵌套异常的合并消息，它们由 sLineBreak 分隔（如你在 Exception.ToString 方法的代码中所见）。

在此情况下使用换行符会产生外观奇怪的输出，但一旦了解这一点，你就可以按喜好格式化，将换行符替换为你选择的符号，或将其分配给字符串列表的 Text 属性。

作为进一步的示例，让我展示引发两个嵌套异常时会发生什么。这是新方法：

```pascal
procedure TFormExceptions.MethodWithTwoNestedExceptions;
begin
  try
    raise Exception.Create('Hello');
  except
    begin
      try
        Exception.RaiseOuterException(
          Exception.Create('Another'));
      except
        Exception.RaiseOuterException(
          Exception.Create('A third'));
      end;
    end;
  end;
end;
```

