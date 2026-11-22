

```
// unguarded call
AddToArray (24);
Show ('Program never gets here');
end;
```

请注意，此方法会调用 AddToArray 过程，该过程必然会引发异常。当异常被处理时，执行流会从处理程序之后继续，而不是从引发异常的代码之后继续。请参考此修改后的方法：

```
procedure TForm1.ButtonRaise2Click(Sender: TObject);
begin
  try
    // this procedure raises an exception
    AddToArray (24);
    Show ('Program never gets here');
  except
    on E: EArrayFull do
      Show ('Handle the exception');
  end;
  Show ('ButtonRaise1Click call completed');
end;
```

最后一次 Show 调用将在第二次之后立即执行，而第一次始终会被忽略。建议运行程序、修改其代码并进行实验，以充分理解引发异常时的程序流程。

> **注意** 鉴于处理异常的代码位置与引发异常的位置不同，能够知道异常实际是在哪个方法中引发的将是一件好事。虽然有方法可以在引发异常时获取堆栈跟踪，并使该信息在处理程序中可用，但这确实是一个高级话题，我不打算在此涵盖。在大多数情况下，Object Pascal 开发人员依赖于第三方库和工具（例如来自 Jedi Component Library 的 JclDebug、MadExcept 或 EurekaLog）。

## finally 块

迄今为止，我提到过但尚未使用的异常处理第四个关键字是 finally。finally 块用于执行某些操作（通常是清理操作），这些操作应始终执行。事实上，无论是否发生异常，finally 块中的语句都会被处理。相反，try 块后面的普通代码仅在未引发异常或异常已被引发并处理时才会执行。换句话说，finally 块中的代码始终在 try 块的代码之后执行，即使引发了异常。

请参考此方法（ExceptFinally 应用程序项目的一部分），它执行一些耗时操作，并在窗体标题中显示其状态：

```
procedure TForm1.btnWrongClick(Sender: TObject);
var
  I, J: Integer;
begin
  Caption := 'Calculating';
  J := 0;
  // long (and wrong) computation...
  for I := 1000 downto 0 do
    J := J + J div I;
  Caption := 'Finished';
  Show ('Total: ' + J.ToString);
end;
```

由于算法中存在错误（变量 I 可能达到 0 值，且也用于除法运算），程序会中断，但不会重置窗体标题。这就是 try-finally 块的用途：

```
procedure TForm1.btnTryFinallyClick(Sender: TObject);
var
  I, J: Integer;
begin
  Caption := 'Calculating';
  J := 0;
  try
    // long (and wrong) computation...
    for I := 1000 downto 0 do
      J := J + J div I;
    Show ('Total: ' + J.ToString);
  finally
    Caption := 'Finished';
  end;
end;
```

当程序执行此函数时，无论是否发生任何类型的异常，它始终会重置光标。此版本函数的缺点是它不处理异常。

## finally 与 except

有趣的是，在 Object Pascal 语言中，try 块后面可以跟 except 或 finally 语句，但不能同时跟两者。鉴于你通常希望同时拥有两个块，典型的解决方案是使用嵌套的 try 块，将内部块与 finally 语句关联，将外部块与 except 语句关联，或者反之，具体取决于情况。以下是 ExceptFinally 应用程序项目中第三个按钮的代码：

```
procedure TForm1.btnTryTryClick(Sender: TObject);
var
  I, J: Integer;
begin
  Caption := 'Calculating';
  J := 0;
  try
    // long (and wrong) computation...
    for I := 1000 downto 0 do
      J := J + J div I;
    Show ('Total: ' + J.ToString);
  except
    on E: EDivByZero do
    begin
      // re-raise the exception with a new message
      raise Exception.Create ('Error in Algorithm');
    end;
  end;
  finally
    Caption := 'Finished';
  end;
end;
```

## 现实世界中的异常

异常是错误报告和错误处理的绝佳机制（指在更大的架构范围内，而不仅限于单个代码片段）。一般来说，异常不应替代检查本地错误条件（尽管有些开发人员确实这样使用）。

例如，如果你不确定文件名，在打开前检查文件是否存在，通常被认为比直接打开文件并使用异常来处理文件不存在的场景更好的方法。然而，在写入文件前检查磁盘空间是否充足，是一种在各处都进行检查意义不大的类型，因为这是一种极罕见的情况。

一种说法是，程序应检查常见的错误条件，并将不寻常和意外的情况留给异常处理机制。当然，两种场景之间的界限往往模糊不清，不同的开发人员会有不同的判断方式。

你必然会使用异常的地方，就是让不同的类和模块相互传递错误条件。与使用异常相比，返回错误代码极其繁琐且容易出错。在组件或库类中引发异常比在事件处理程序中更常见。你可能会编写大量代码而既不引发也不处理异常。

相反，在日常代码中极其重要且非常常见的是使用 finally 块来在发生异常时保护资源。你应始终使用 finally 语句保护引用外部资源的代码块，以避免在引发异常时发生资源泄漏。每当在单个函数或方法中打开和关闭、连接和断开、创建和销毁某物时，都需要使用 finally 语句。

最终，finally 语句让你即使在引发异常时也能保持程序稳定，使用户能够继续使用应用程序，或者（在出现更严重问题时）有序地关闭应用程序。

## 全局异常处理

如果事件处理程序引发的异常停止了标准执行流程，如果未找到异常处理程序，是否也会终止程序？对于控制台应用程序或其他特殊用途的代码结构来说，情况确实如此，而大多数可视化应用程序（包括基于 VCL 或 FireMonkey 库的应用程序）都有一个全局消息处理循环，它将每次执行包装在 try-except 块中，因此如果在事件处理程序中引发异常，该异常会被捕获。

此时会发生什么取决于库，但通常有一种编程方式可以使用全局处理程序拦截这些异常，或者显示错误消息。尽管某些细节有所不同，这对 VCL 和 FireMonkey 都适用。在之前的演示中，你在引发异常时看到了一个简单的错误消息。

如果你想更改该行为，可以处理全局 Application 对象的 OnException 事件。尽管此操作更多涉及应用程序的可视化库和事件处理方面，但它也与异常处理相关，因此值得在此介绍。

我采用了之前的应用程序项目，将其命名为 ErrorLog，并向主窗体添加了一个新方法：

```
public procedure LogException (Sender: TObject; E: Exception);
```

在 OnCreate 事件处理程序中，我添加了将方法挂钩到全局 OnException 事件的代码，之后我编写了全局处理程序的实际代码：

```
procedure TForm1.FormCreate(Sender: TObject);
begin
  Application.OnException := LogException;
end;

procedure TForm1.LogException(Sender: TObject; E: Exception);
begin
  Show('Exception ' + E.Message);
end;
```

> **注意** 你将在下一章中了解如何将方法指针分配给事件（如我上面所做）的详细信息。

在全局异常处理程序中添加新方法后，程序会将错误消息写入输出，而不会因错误消息停止应用程序。

## 异常与构造函数

围绕异常存在一个稍微高级一些的问题，即当在对象的构造函数中引发异常时会发生什么。并非所有 Object Pascal 程序员都知道，在这种情况下，该对象的析构函数（如果可用）会被调用。

了解这一点很重要，因为这意味着析构函数可能会针对部分初始化的对象被调用。理所当然地认为内部对象在析构函数中存在（因为它们在构造函数中创建），在实际发生错误时（即在第一个异常被处理之前引发另一个异常）可能会让你陷入危险境地。

这也意味着，try-finally 的正确顺序应涉及在块之外创建对象，因为编译器会自动保护它。因此，如果构造函数失败，无需释放对象。这就是为什么在 Object Pascal 中，保护对象的标准编码风格是编写：

```
AnObject := AClass.Create;
try
  // use the object...
finally
  AnObject.Free;
end;
```

