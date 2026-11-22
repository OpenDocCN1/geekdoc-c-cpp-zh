

hidden _AddRef 和 _Release 调用) 实际的引用计数机制取决于特定的实现。在上一个示例中，引用计数确实在起作用，因为 TInterfacedObject 类方法中的代码（此处列出的略微简化版本）：

```pascal
function TInterfacedObject._AddRef: Integer;
begin
  Result := AtomicIncrement(FRefCount);
end;
function TInterfacedObject._Release: Integer;
begin
  Result := AtomicDecrement(FRefCount);
  if Result = 0 then
    begin
      Destroy;
    end;
end;
end;
```

注意 在基于自动引用计数（ARC）的移动平台上，场景截然不同，因为在这种情况下，引用计数机制既适用于常规对象引用，也适用于基于接口的变量。在这种情况下，该机制非常平滑且覆盖整个系统，无法禁用。有关 ARC 的更多内容，包括 ARC 和接口，请参见第 13 章。另外，从 Delphi 10.1 Berlin 开始，桌面平台上的接口引用行为也可以修改，如“弱引用和不安全接口引用”节中所述。

现在考虑另一个实现 IInterface 且也位于 RTL（在 Generics.Defaults 单元）中的基类 TSingletonImplementation。这个命名古怪的类基本上禁用了实际的引用计数机制：

```pascal
function TSingletonImplementation._AddRef: Integer;
begin
  Result := -1;
end;
function TSingletonImplementation._Release: Integer;
begin
  Result := -1;
end;
```

注意 这个类名实在是个误称，因为它与单例模式毫无关系。我们将在下一章中看到这种模式的示例。

虽然 TSingletonImplementation 不常用，但还有另一个类实现了接口并禁用了引用计数机制，仅仅是因为它有自己的内存管理模型，那就是常用的 TComponent 类。如果你想要一个实现接口的自定义组件，你不必担心引用计数和内存管理。我们将在本章末尾的“使用接口实现模式”节中看到一个实现接口的自定义组件示例。

## 混合引用中的错误

使用对象时，通常应该只使用对象变量或只使用接口变量来访问它们。混合这两种方法会破坏 Object Pascal 提供的引用计数方案，并可能导致极难追踪的内存错误。在实践中，如果你决定使用接口，那么可能应该专门使用基于接口的变量。

以下是许多可能的类似情况中的一个示例。假设你有一个接口、一个实现该接口的类，以及一个将接口作为参数的全局过程：

```pascal
type
  IMyInterface = interface
    ['{F7BEADFD-ED10-404B-B80C-5B232CF3F272}']
  procedure Show;
end;

TMyInfobject = class (TInterfacedObject, IMyInterface)
  public
  procedure Show;
end;

procedure ShowThat (anIntf: IMyInterface);
begin
  anIntf.Show;
end;
```

代码看起来非常简单且 100% 正确。可能出问题的是调用过程的方式（此代码属于 IntfError 应用程序项目的一部分）：

```pascal
procedure TForm1.btnMixClick(Sender: TObject);
var
  anobj: TMyInfobject;
begin
  anobj := TMyInfobject.Create;
  try
    ShowThat (anobj);
  finally
    anobj.Free;
  end;
end;
```

调用时。问题在于内存管理的方式。最初，对象的引用计数为零，因为没有接口引用它。进入 ShowThat 过程时，引用计数增加到 1。这没问题，调用会进行。现在，退出过程时引用计数减少并变为零，因此对象被销毁。换句话说，当你将 anObj 传递给过程时，它就会被销毁，这确实很尴尬。如果你运行此代码，它会因内存错误而失败（除非你在移动设备上运行并因此使用 ARC，在这种情况下它会运行顺畅）。

可能有多种解决方案。你可以人为增加引用计数并使用其他低级技巧。但真正的解决方案是不要混合接口和对象引用，而应仅使用接口来引用对象（此代码再次取自 IntfError 应用程序项目）：

```pascal
procedure TForm1.btnInfOnlyClick(Sender: TObject);
var
  anObj: IMyInterface;
begin
  anObj := TMyInfObject.Create;
  ShowThat (anObj);
end;
```

在这种情况下，解决方案唾手可得，但在许多其他情况下，很难写出正确的代码。再次强调，经验法则是避免混合不同类型的引用……但请继续阅读下一节，了解一些最近的替代方法。

## 弱引用和不安全接口引用

从 Delphi 10.1 Berlin 开始，Object Pascal 语言在所有平台上（包括 Win32 和 Win64）提供了一种新的接口引用管理模型。正如我们将在第 13 章中详细看到的那样，移动编译器实现了 ARC 内存管理。

ARC 的一个附加功能是能够定义接口的弱引用，即不增加或减少引用计数的引用。弱引用是受管理的，因此虽然引用计数不会增加，但当实际对象超出作用域时，弱引用会重新设置为 nil。另一个相关功能是使用不安全引用完全禁用引用机制——这与基本指针并无太大区别。

在引用计数处于活动状态的常见场景中，你可以有如下代码，它依赖引用计数来释放临时对象：

```pascal
procedure TForm3.Button2Click(Sender: TObject);
var
  one: ISimpleInterface;
begin
  one := TObjectOne.Create;
  one.DoSomething;
end;
```

如果对象具有标准引用计数实现，而你想要创建一个不计入引用总数的接口引用，该怎么办？你现在可以通过在接口变量声明中添加 [unsafe] 属性来实现这一点，将上述代码更改为：

```pascal
procedure TForm3.Button2Click(Sender: TObject);
var
  [unsafe] one: ISimpleInterface;
begin
  one := TObjectOne.Create;
  one.DoSomething;
end;
```

但这并非好主意，因为上述代码会导致内存泄漏。通过禁用引用计数，当变量超出作用域时，什么都不会发生。有些场景下这很有好处，因为你仍然可以使用接口而不触发额外的引用。换句话说，不安全引用被视为……指针，没有额外的编译器支持。

在考虑使用 unsafe 属性来拥有不增加计数的引用之前，请考虑在大多数情况下还有另一个更好的选择，即使用弱引用。弱引用也避免增加引用计数，但它们是受管理的。这意味着系统会跟踪弱引用，如果实际对象被删除，它会将弱引用设置为 nil。而使用不安全引用时，你无法知道目标对象的状态（这种情况称为悬空引用）。

弱引用在哪些场景下有用？一个经典案例是两个对象互相引用。在这种情况下，对象会人为地膨胀其他对象的引用计数，因此它们基本上会永远留在内存中（引用计数设置为 1），即使它们变得不可达。

作为示例，请考虑以下接口，它接受对同一类型另一个接口的引用，以及一个带有内部引用的实现类：

```pascal
type
  ISimpleInterface = interface
    procedure DoSomething;
    procedure AddObjectRef (simple: ISimpleInterface);
  end;
TObjectOne = class (TInterfacedObject, ISimpleInterface)
private
```

