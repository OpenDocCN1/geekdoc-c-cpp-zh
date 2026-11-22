

## 接口约束

与其将泛型类限制为特定的类，通常更灵活的做是只接受实现给定接口的类作为类型参数。这样就可以在泛型类型的实例上调用接口。在C#语言中，对泛型使用接口约束也非常常见。让我先通过一个示例（来自IntfConstraint应用程序项目）向你展示。首先，我们需要声明一个接口：

```
type
  IGetValue = interface
    ['{6700EECD-2CD4-4CD1-A1A2-07973D902444}']
    function GetValue: Integer;
    procedure SetValue (Value: Integer);
    property Value: Integer read GetValue write SetValue;
  end;
```

接下来，我们可以定义一个实现它的类：

```
type
  TGetValue = class (TSingletonImplementation, IGetValue)
  private
    FValue: Integer;
  public
    constructor Create (Value: Integer = 0);
    function GetValue: Integer;
    procedure SetValue (Value: Integer);
  end;
```

在定义限制为实现给定接口的类型的泛型类时，事情开始变得有趣：

```
type
  TIntfClass<T: IGetValue> = class
  private
    val1, val2: T; // or IGetValue
  public
    procedure Set1 (val: T);
    procedure Set2 (val: T);
    function GetMin: Integer;
    function GetAverage: Integer;
    procedure IncreaseByTen;
  end;
```

请注意，在该类泛型方法的代码中，我们可以编写，例如：

```
function TIntfClass<T>.GetMin: Integer;
begin
  Result := min (val1.GetValue, val2.GetValue);
end;
procedure TIntfClass<T>.IncreaseByTen;
begin
  val1.SetValue (val1.GetValue + 10);
  val2.Value := val2.Value + 10;
end;
```

有了所有这些定义，我们现在可以按如下方式使用泛型类：

```
procedure TFormIntfConstraint.btnValueClick(
  Sender: TObject);
var
  iClass: TIntfClass<TGetValue>;
begin
  iClass := TIntfClass<TGetValue>.Create;
  try
    iClass.Set1 (TGetValue.Create (5));
    iClass.Set2 (TGetValue.Create (25));
    Show ('Average: ' + IntToStr (iClass.GetAverage));
    iClass.IncreaseByTen;
    Show ('Min: ' + IntToStr (iClass.GetMin));
  finally
    iClass.val1.Free;
    iClass.val2.Free;
    iClass.Free;
  end;
end;
```

为了展示这个泛型类的灵活性，我为该接口创建了另一个完全不同的实现：

```
TButtonValue = class (TButton, IGetValue)
public
  function GetValue: Integer;
  procedure SetValue (Value: Integer);
  Class function MakeButton (Owner: TComponent;
    Parent: TWinControl): TButtonValue;
end;
```

```
function TButtonValue.GetValue: Integer;
begin
  Result := Left;
end;
```

```
procedure TButtonValue.SetValue(Value: Integer);
begin
  Left := value;
end;
```

该类函数（未在书中列出）在Parent控件中随机位置创建一个按钮，并用于以下示例代码：

```
procedure TFormIntfConstraint.btnValueButtonClick(
  Sender: TObject);
var
  iClass: TIntfClass<TButtonValue>;
begin
  iClass := TIntfClass<TButtonValue>.Create;
try
  iClass.Set1 (TButtonValue.MakeButton (
    self, ScrollBox1));
  iClass.Set2 (TButtonValue.MakeButton (
    self, ScrollBox1));
  Show ('Average: ' + IntToStr (iClass.GetAverage));
  Show ('Min: ' + IntToStr (iClass.GetMin));
  iClass.IncreaseByTen;
  Show ('New Average: ' + IntToStr (iClass.GetAverage));
finally
  iClass.Free;
end;
end;
```

## 接口引用与泛型接口约束

在上一个示例中，我定义了一个可与任何实现给定接口的对象一起工作的泛型类。我本可以通过基于接口引用创建标准（非泛型）类来获得类似的效果。事实上，我本可以定义一个这样的类（同样是IntfConstraint应用程序项目的一部分）：

```
type
  TPlainIntfClass = class
    private
      val1, val2: IGetValue;
    public
      procedure Set1 (val: IGetValue);
      procedure Set2 (val: IGetValue);
      Function GetMin: Integer;
      Function GetAverage: Integer;
      procedure IncreaseByTen;
    end;
```

这两种方法有什么不同？第一个区别是，在上面的类中，你可以将两个不同类型的对象传递给设置器方法，前提是它们的类都实现了给定接口，而在泛型版本中，你只能传递给定类型的对象（对于泛型类的任何给定实例）。因此，泛型版本在类型检查方面更加保守和严格。

在我看来，关键区别在于，使用基于接口的版本意味着Object Pascal的引用计数机制在起作用，而使用泛型版本时，类处理的是给定类型的普通对象，不涉及引用计数。

此外，泛型版本可以有多个约束，例如构造函数约束，并允许你使用各种泛型函数（例如询问泛型类型的实际类型），而使用接口时则无法做到这一点。（事实上，使用接口时，你无法访问基础TObject方法）。

换句话说，使用带有接口约束的泛型类可以在不承受接口弊端的情况下获得接口的优点。不过，值得注意的是，在大多数情况下，这两种方法是等价的，而在其他情况下，基于接口的解决方案会更灵活。

## 默认构造函数约束

还有另一种可能的泛型类型约束，称为默认构造函数或无参数构造函数。如果你需要调用默认构造函数来创建泛型类型的新对象（例如用于填充列表），可以使用此约束。在理论上（根据文档），编译器应该只允许你对具有默认构造函数的类型使用它。在实践中，如果不存在默认构造函数，编译器会放行并调用TObject的默认构造函数。

带有构造函数应用的泛型类可以写成如下形式（此示例摘自TIntfConstructor应用程序项目）：

```
type
  TConstrClass<T: class, constructor> = class
  private
    val: T;
  public
    constructor Create;
    function Get: T;
  end;
```

> note 你也可以不带class约束而指定构造函数约束，因为前者可能隐含后者。同时列出两者可以使代码更易读。

有了这个声明，你可以使用构造函数创建泛型内部对象，而无需预先知道其实际类型，并编写：

```
constructor TConstrClass<T>.Create;
begin
  val := T.Create;
end;
```

我们如何使用这个泛型类，实际规则是什么？在下一个示例中，我定义了两个类，一个带有默认（无参数）构造函数，第二个带有一个参数的单个构造函数：

```
type
  TSimpleConst = class
    public
      Value: Integer;
      constructor Create; // set value to 10
    end;
  TParamConst = class
    public
      Value: Integer;
      constructor Create (I: Integer); // set value to I
    end;
```

如前所述，理论上你应该只能使用第一个类，而在实践中，你可以同时使用两者：

```
var
  constructObj: TConstrClass<TSimpleConst>;
  paramCostObj: TConstrClass<TParamConst>;
begin
  constructObj := TConstrClass<TSimpleConst>.Create;
  Show ('Value 1: ' + IntToStr (constructObj.Get.Value));
  paramCostObj := TConstrClass<TParamConst>.Create;
  Show ('Value 2: ' + IntToStr (paramCostObj.Get.Value));
```

这段代码的输出是：

```
Value 1: 10
Value 2: 0
```

事实上，第二个对象从未被初始化。如果你调试应用程序并跟踪到代码，你会看到对TObject.Create的调用（我认为这是错误的）。请注意，如果你尝试直接调用：

```
with TParamConst.Create do
```

编译器将（正确地）引发错误：

```
[DCC Error] E2035 Not enough actual parameters
```

**note** 即使对TParamConst.Create的直接调用会在编译时失败（如这里所述），使用类引用或任何其他形式的间接调用的类似调用都会成功，这可能解释了构造函数约束效果的行为。

