

```
TSampleClass<Integer>
data: 0
type: Integer
size: 4
TSampleClass<string>
data: string
type: string
size: 4
TSampleClass<double>
data: 0
type: Double
size: 8
```

请注意，您也可以在泛型类上下文之外，针对特定类型使用泛型类型函数。例如，您可以编写：

```
var
  I: Integer;
  s: string;
begin
  I := Default (Integer);
  Show ('Default Integer: ' + IntToStr (I));
  s := Default (string);
  Show ('Default string: ' + s);
  Show ('TypeInfo string: ' +
    GetTypeName (TypeInfo (string)));
```

这是平凡的输出：

```
Default Integer: 0
Default String:
TypeInfo String: string
```

**注意** 您不能将 `TypeInfo` 调用应用于变量，例如上面代码中的 `TypeInfo(s)`，而只能应用于类型。

## 泛型类的类构造函数

当您为泛型类定义类构造函数时，会出现一种非常有趣的情况。事实上，编译器会生成这样的构造函数，并为每个泛型类实例（即使用泛型模板定义的每个实际类型）调用它。这非常有趣，因为如果没有类构造函数，为您将在程序中创建的泛型类的每个实际实例执行初始化代码将非常复杂。

例如，考虑一个带有某些类数据的泛型类。您将为每个泛型类实例获得此类数据的一个实例。如果您需要为此类数据分配初始值，则不能使用单元初始化代码，因为在定义泛型类的单元中，您不知道将需要哪些实际类。

以下是从 GenericClassCtor 应用程序项目中摘录的一个最简示例，展示了带有用于初始化 DataSize 类字段的类构造函数的泛型类：

```
type
  TGenericWithClassCtor<T> = class
  private
    FData: T;
    procedure SetData(const Value: T);
  public
    class constructor Create;
    property Data: T read FData write SetData;
    class var
      DataSize: Integer;
  end;
```

以下是泛型类构造函数的代码，它使用一个内部字符串列表（有关实现详细信息，请参阅完整源代码）来跟踪实际调用了哪些类构造函数：

```
class constructor TGenericWithClassCtor<T>.Create;
begin
  DataSize := Sizeof (T);
  ListSequence.Add(ClassName);
end;
```

演示程序创建并使用了泛型类的几个实例，还为第三个实例声明了数据类型，该类型将被链接器移除：

```
var
  genInt: TGenericWithClassCtor<SmallInt>;
  genStr: TGenericWithClassCtor<string>;
type
  TGenDouble = TGenericWithClassCtor<Double>;
```

如果要求程序显示 ListSequence 字符串列表的内容，您将只看到实际已初始化的类型：

```
TGenericWithClassCtor<System.SmallInt>
TGenericWithClassCtor<System.string>
```

但是，如果在不同单元中基于相同数据类型创建泛型实例，链接器可能无法按预期工作，您将对同一个泛型类构造函数进行多次调用（或者更准确地说，对同一类型有两个泛型类构造函数）。

**注意** 要解决类似问题并不容易。为了避免重复初始化，您可能需要检查类构造函数是否已执行。不过，总的来说，这个问题是泛型类更全面的局限性的一部分，也是链接器无法优化它们的原因。

我在本示例的次要单元中添加了一个名为 useless 的过程，取消注释后，它将突出显示该问题，初始化序列如下：

```
TGenericWithClassCtor<System.string>
TGenericWithClassCtor<System.SmallInt>
TGenericWithClassCtor<System.string>
```

## 泛型约束

如我们所见，在泛型类的方法中，您对泛型类型值能做的事情很少。您可以传递它（即赋值）并执行我刚才介绍的泛型类型函数允许的有限操作。

要能够对泛型类类型执行一些实际操作，您通常需要对其施加约束。例如，如果将泛型类型限制为类，编译器将允许您在其上调用所有 `TObject` 方法。您还可以进一步将类约束为给定层次结构的一部分或实现特定接口，从而可以在泛型类型的实例上调用类或接口方法。

## 类约束

您可以采用的最简单约束是类约束。要使用它，可以这样声明泛型类型：

```
type
  TSampleClass<T: class> = class
```

通过指定类约束，您表示只能将对象类型用作泛型类型。使用以下声明（摘自 `ClassConstraint` 应用程序项目）：

```
type
  TSampleClass<T: class> = class
    private
      data: T;
    public
    procedure One;
    function ReadT: T;
    procedure SetT (T: T);
  end;
```

您可以创建前两个实例，但不能创建第三个：

```
sample1: TSampleClass<TButton>;
sample2: TSampleClass<TStrings>;
sample3: TSampleClass<Integer>; // Error
```

此最后声明会导致编译器错误：

```
E2511 Type parameter 'T' must be a class type
```

指示此约束有什么优势？在泛型类方法中，您现在可以调用任何 `TObject` 方法，包括虚方法！这是 `TSampleClass` 泛型类的 `One` 方法：

```
procedure TSampleClass<T>.One;
begin
if Assigned (data) then
begin
Form30.Show ('ClassName: ' + data.ClassName);
Form30.Show ('Size: ' + IntToStr (data.InstanceSize));
Form30.Show ('ToString: ' + data.ToString);
end;
end;
```

**注意** 这里有两点评论。第一点是 `InstanceSize` 返回对象的实际大小，与我们之前使用的通用 `sizeof` 函数不同，后者返回引用类型的大小。第二点，请注意 `TObject` 类的 `ToString` 方法的使用。

您可以尝试该程序以查看其实际效果，因为它定义并使用了泛型类型的几个实例，如以下代码片段所示：

```
var
sample1: TSampleClass<TButton>;
begin
sample1 := TSampleClass<TButton>.Create;
try
sample1.SetT (Sender as TButton);
sample1.One;
finally
sample1.Free;
end;
```

请注意，通过声明带有自定义 `ToString` 方法的类，当数据对象为特定类型时，将调用此版本，而不考虑提供给泛型类型的实际类型。换句话说，如果您有一个 `TButton` 的派生类型，如：

```
type
TMyButton = class (TButton)
public
function ToString: string; override;
end;
```

您可以将此对象作为 `TSampleClass<TButton>` 的值传递，或定义泛型类型的特定实例，在两种情况下，调用 One 最终都会执行 `ToString` 的特定版本：

```
var
sample1: TSampleClass<TButton>;
sample2: TSampleClass<TMyButton>;
mb: TMyButton;
begin
...
sample1.SetT (mb);
sample1.One;
sample2.SetT (mb);
sample2.One;
end;
```

与类约束类似，您可以使用记录约束，声明如下：

```
type
TSampleRec<T: record> = class
```

但是，不同记录之间共有的东西很少（没有共同祖先），因此此声明有些局限。

## 特定类约束

如果您的泛型类需要处理特定子集的类（特定层次结构），您可能需要诉诸基于给定基类的约束。例如，如果您想声明：

```
type
TCompClass<T: TComponent> = class
```

此泛型类的实例只能应用于组件类，即任何 `TComponent` 的派生类。这使您能够拥有一个非常特定的泛型类型（是的，这听起来很奇怪，但事实如此），编译器将允许您在处理泛型类型时使用 `TComponent` 类的所有方法。

如果这看起来非常强大，请三思而后行。如果您考虑到可以通过继承和类型兼容性规则来实现，您可能能够使用传统的面向对象技术来解决相同的问题，而不必使用泛型类。我不是说特定类约束永远没有用，但它当然不如更高级别的类约束或（我发现非常有趣的）基于接口的约束强大。

