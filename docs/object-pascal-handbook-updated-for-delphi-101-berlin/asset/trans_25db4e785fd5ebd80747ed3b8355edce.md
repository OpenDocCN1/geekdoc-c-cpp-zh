

end;

上述方法获取给定键映射的对象，并使用其数据。在幕后，首次使用特定对象时，属性访问方法会触发加载 TCustomer 对象的全部数据。

## 字典与字符串列表

多年来，许多 Object Pascal 开发者（包括我自己）都过度使用了 TStringList 类。你不仅可以将其用于普通字符串列表和名称/值对列表，还可以将其用于存储与字符串关联的对象列表并搜索这些对象。自引入泛型以来，使用泛型远比将这种工具当作瑞士军刀一样万能使用要好得多。

特定且专注的容器类是更好的选择。例如，一个具有字符串键和对象值的泛型 TDictionary 通常比字符串列表在两个方面更好：代码更清晰、更安全，因为涉及的类型转换更少；执行速度更快，因为字典使用哈希表。

为了演示这些差异，我编写了一个名为 StringListVsDictionary 的简单应用程序项目。其主窗体存储两个相同的列表，声明如下：

```pascal
private
  slist: TStringList;
  sdict: TDictionary<string, TMyObject>;
```

列表通过一个循环填充随机但相同的条目，该循环重复以下代码：

```pascal
slist.AddObject(aName, anObject);
sdict.Add(aName, anObject);
```

两个按钮检索列表的每个元素，并按名称在每个列表中进行搜索。两种方法都扫描字符串列表以获取值，但第一种方法在字符串列表中定位对象，而第二种方法使用字典。请注意，在第一种情况下，你需要使用 as 转换来获取给定类型，而字典已绑定到该类。以下是两种方法的主循环：

```pascal
theTotal := 0;
for i := 0 to slist.Count - 1 do
begin
  aName := slist[i];
  // now search for it
  anIndex := slist.IndexOf(aName);
  // get the object
  anObject := slist.Objects[anIndex] as TMyObject;
  Inc(theTotal, anObject.Value);
end;
theTotal := 0;
for i := 0 to slist.Count - 1 do
begin
  aName := slist[i];
  // get the object
  anObject := sdict.Items[aName];
  Inc(theTotal, anObject.Value);
end;
```

我不想按顺序访问字符串，而是想计算在排序后的字符串列表（执行二分查找）中搜索所需的时间，与字典的哈希键相比。不出所料，字典更快，以下是一次测试的毫秒数：

```
Total: 99493811
StringList: 2839
Total: 99493811
Dictionary: 686
```

结果相同，因为初始值相同，但时间差异很大，对于一百万个条目，字典大约只需四分之一的时间。

## 泛型接口

在“排序 TList<T>”一节中，你可能注意到了一种相当奇怪的预定义接口用法，该接口具有泛型声明。值得详细探讨这种技术，因为它打开了重大机遇。

首先要注意的技术要点是，定义泛型接口是完全合法的，如我在 GenericInterface 应用程序项目中所做：

```pascal
type
  IGetValue<T> = interface
    function GetValue: T;
    procedure SetValue(value: T);
  end;
```

> 这是 IntfConstraints 应用程序项目中 IGetValue 接口的泛型版本，已在本章前一节“接口约束”中介绍。在那种情况下，接口具有 Integer 值，而现在它具有泛型值。

请注意，与标准接口不同，对于泛型接口，你不需要指定用作接口 ID（或 IID）的 GUID。编译器会为泛型接口的每个实例生成一个 IID，即使是隐式声明的。事实上，你不必创建泛型接口的特定实例来实现它，而是可以定义一个实现泛型接口的泛型类：

```pascal
type
  TGetValue<T> = class(TInterfacedObject, IGetValue<T>)
  private
    fValue: T;
  public
    constructor Create(Value: T);
    destructor Destroy; override;
    function GetValue: T;
    procedure SetValue(Value: T);
  end;
```

构造函数分配对象的初始值，而析构函数的唯一目的是记录对象已被销毁。我们可以通过编写以下代码创建此泛型类的实例（从而在幕后生成接口类型的特定实例）：

```pascal
procedure TFormGenericInterface.btnValueClick(
  Sender: TObject);
var
  aval: TGetValue<string>;
begin
  aval := TGetValue<string>.Create(Caption);
  try
    Show('TGetValue value: ' + aval.GetValue);
  finally
    aval.Free;
  end;
end;
```

另一种方法，如我们过去在 IntfConstraints 应用程序项目中所见，是使用相应类型的接口变量，使特定接口类型定义显式化（而非像前面代码片段中那样隐式）：

```pascal
procedure TFormGenericInterface.btnValueClick(
  Sender: TObject);
var
  aval: IGetValue<string>;
begin
  aval := TGetValue<string>.Create(Caption);
  Show('TGetValue value: ' + aval.GetValue);
  // freed automatically, as it is reference counted
end;
```

当然，我们也可以定义实现泛型接口的特定类，如下面的场景所示（来自 GenericInterface 应用程序项目）：

```pascal
type
  TButtonValue = class(TButton, IGetValue<Integer>)
  public
    function GetValue: Integer;
    procedure SetValue(Value: Integer);
    class function MakeTButtonValue(Owner: TComponent; Parent: TWinControl): TButtonValue;
  end;
```

请注意，虽然 TGetValue<> 泛型类实现了泛型 IGetValue<> 接口，但 TButtonValue 特定类实现了 IGetValue<Integer> 特定接口。具体来说，如之前的示例所示，该接口被重新映射到控件的 Left 属性：

```pascal
function TButtonValue.GetValue: Integer;
begin
  Result := Left;
end;
```

在上面的类中，MakeTButtonValue 类函数是一个现成的方法，用于创建该类的对象。此方法由主窗体的第三个按钮使用，如下所示：

```pascal
procedure TFormGenericInterface.btnValueButtonClick(
  Sender: TObject);
var
  iVal: IGetValue<Integer>;
begin
  iVal := TButtonValue.MakeTButtonValue(self, ScrollBox1);
  Show('Button value: ' + IntToStr(iVal.GetValue));
end;
```

虽然这与泛型类完全无关，以下是 MakeTButtonValue 类函数的实现：

```pascal
class function TButtonValue.MakeTButtonValue(
  Owner: TComponent; Parent: TWinControl): TButtonValue;
begin
  Result := TButtonValue.Create(Owner);
  Result.Parent := Parent;
  Result.SetBounds(Random(Parent.Width),
    Random(Parent.Height), Result.Width, Result.Height);
  Result.Text := 'btn' +
end;
```

## 预定义泛型接口

现在我们已经探讨了如何定义泛型接口，并将其与泛型类和特定类的使用相结合，可以重新审视 Generics.defaults 单元。该单元定义了两个泛型比较接口：

- IComparer<T> 具有 Compare 方法
- IEqualityComparer<T> 具有 Equals 和 GetHashCode 方法

这些接口由一些泛型类和特定类实现，如下所示（无实现细节）：

```pascal
type
  TComparer<T> = class(TInterfacedObject, IComparer<T>);
  IEqualityComparer<T> = class(TInterfacedObject, IEqualityComparer<T>);
  TCustomComparer<T> = class(TSingletonImplementation, IComparer<T>, IEqualityComparer<T>);
  TStringComparer = class(TCustomComparer<string>);
```

在上面的清单中，你可以看到，接口的泛型实现所使用的基类要么是经典的引用计数 `TInterfacedObject` 类，要么是新的 `TSingletonImplementation` 类。这是一个命名奇怪的类，它提供了无引用计数的 `TInterface` 基本实现。

**note** 单例一词通常用于定义只能创建一个实例的类，而不是没有引用计数的类。我认为这相当是一个误称。

如我们在本章前一节“排序 TList<T>”中已见，这些比较类被泛型容器使用。不过，为了使事情更加复杂，Generics.defaults 单元大量依赖匿名方法，因此你可能应该在阅读下一章后再查看它。

## Object Pascal 中的智能指针

在接触泛型时，你可能会错误地认为这种语言结构主要用于集合。虽然这是使用泛型类的最简单情况，也是书籍和文档中非常常见的第一个示例，但泛型的用途远超集合（或容器）类的范畴。在本章的最后一个示例中，我将向你展示一个非集合泛型类型，即智能指针的定义。

如果你来自 Object Pascal 背景，可能没有听说过智能指针，这是一个来自 C++ 语言的概念。在 C++ 中，你可以拥有指向对象的指针，需要直接手动管理内存，以及由系统自动管理但存在许多其他限制（包括缺乏多态性）的局部对象变量。智能指针的想法是使用局部

