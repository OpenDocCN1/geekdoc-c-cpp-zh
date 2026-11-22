

## TValue 结构

```pascal
begin
ListBox1.Items.Add('PACKAGE ' + aPackage.Name);
for aType in aPackage.GetTypes do
if aType.IsInstance then
begin
ListBox1.Items.Add(' - ' + aType.QualifiedName);
end;
end;
end;
```

在 Object Pascal 中，包可以用于向开发环境添加组件，如第 11 章所示。但是，包也可以在运行时使用，部署一个带有几个运行时包的主可执行文件，而不是一个单一的、更大的可执行文件。如果你熟悉 Windows 开发，包的作用类似于 DLL（从技术上讲它们就是 DLL），或者更准确地说是 .NET 程序集。虽然包在 Windows 上起着非常重要的作用，但目前不支持在移动平台上使用（这也受操作系统应用程序部署限制的影响，例如 iOS）。

新的扩展 RTTI 不仅让你浏览程序的内部结构，还提供特定信息，包括属性和字段值。虽然 TypInfo 单元提供了 GetPropValue 函数来访问泛型属性并检索带有其值的变体类型，但新的 RTTI 单元使用不同的结构来保存无类型元素，即 TValue 记录。

此记录可以存储几乎任何可能的 Object Pascal 数据类型，方法是跟踪原始数据表示，同时保存数据及其数据类型。它能做的是以给定格式读取和写入数据。如果你向 TValue 写入一个 Integer，则只能从中读取一个 Integer。如果你写入一个字符串，则可以读回该字符串。

它不能做的是在一种格式与另一种格式之间转换。因此，即使 TValue 具有 AsString 和 AsInteger 方法，你也只能在数据确实表示字符串时使用前者，只能在最初分配了整数时使用后者。例如，在这种情况下，你可以使用 AsInteger 方法，如果你调用 IsOrdinal 方法，它将返回 True：

```pascal
var
v1: TValue;
begin
v1 := 100;
if v1.IsOrdinal then
Log (IntToStr (v1.AsInteger));
end;
```

但是，你不能使用 AsString 方法，这将引发无效类型转换异常：

```pascal
var
  v1: TValue;
begin
  v1 := 100;
  Log (v1.AsString);
end;
```

不过，如果你需要字符串表示形式，可以使用 ToString 方法，它包含一个大的 case 语句，尝试适应大多数数据类型：

```pascal
var
  v1: TValue;
begin
  v1 := 100;
  Log (v1.ToString);
end;
```

你可能通过阅读 Barry Kelly 的话来更好地理解，他是曾在 Embarcadero R&D 团队工作并参与 RTTI 开发的成员：

> TValue 是用于将值封送到和从基于 RTTI 的方法调用、字段和属性读写的类型。
> 它在某种程度上类似于 Variant，但更贴合 Object Pascal 类型系统；例如，可以直接存储实例，以及集合、类引用等。它也更严格地类型化，并且不会（例如）执行静默的字符串到数字转换。

现在你更好地理解了它的作用，让我们来看看 TValue 记录的实际功能。它具有一组用于分配和提取实际值的高级方法，以及一组基于低级指针的方法。我将专注于第一组。对于分配值，TValue 定义了几个 Implicit 运算符，允许你执行直接赋值，如上述代码片段所示：

```pascal
class operator Implicit(const Value: string): TValue;
class operator Implicit(Value: Integer): TValue;
class operator Implicit(Value: Extended): TValue;
class operator Implicit(Value: Int64): TValue;
class operator Implicit(Value: TObject): TValue;
class operator Implicit(Value: TClass): TValue;
class operator Implicit(Value: Boolean): TValue;
```

所有这些运算符所做的就是调用 From 泛型类方法：

```pascal
class function From<T>(const Value: T): TValue; static;
```

当你调用这些类函数时，需要指定数据类型并传递该类型的值，如下面的代码所示，替换了前面代码片段中值 100 的赋值：

```pascal
v1 := TValue.From<Integer>(100);
```

这是一种将任何数据类型移入 TValue 的通用技术。一旦数据被分配，你可以使用几种方法来测试其类型：

```pascal
property Kind: TTypeKind read GetTypeKind;
function IsObject: Boolean;
function IsClass: Boolean;
function IsOrdinal: Boolean;
function IsType<T>: Boolean; overload;
function IsArray: Boolean;
```

请注意，泛型 IsType 可用于几乎任何数据类型。

有相应的方法用于提取数据，但同样，你只能使用与 TValue 中实际存储的数据兼容的方法，因为不会进行任何转换：

```pascal
function AsObject: TObject;
function AsClass: TClass;
function AsOrdinal: Int64;
function AsType<T>: T;
function AsInteger: Integer;
function AsBoolean: Boolean;
function AsExtended: Extended;
function AsInt64: Int64;
function AsInterface: IInterface;
function AsString: string;
function AsVariant: Variant;
function AsCurrency: Currency;
```

其中一些方法带有 Try 版本，在数据类型不兼容时返回 False 而不是引发异常。还有一些有限的转换方法，最相关的是泛型 Cast 和我已在代码中使用的 ToString 函数：

```pascal
function Cast<T>: TValue; overload;
function ToString: string;
```

## 使用 TValue 读取属性

TValue 的重要性在于，这是使用扩展 RTTI 和 rtti 单元访问属性和字段值时使用的结构。作为 TValue 使用的实际示例，我们可以使用此记录类型来访问 TButton 对象的公开属性和私有字段，如下面的代码所示（RttiAccess 应用程序项目的一部分）：

```pascal
var
  context: TRttiContext;
  aType: TRttiType;
  aProperty: TRttiProperty;
  aValue: TValue;
  aField: TRttiField;
begin
  aType := context.GetType(TButton);
  aProperty := aType.GetProperty('Text');
  aValue := aProperty.GetValue(Sender);
  Show (aValue.AsString);
  aField := aType.GetField('FDesignInfo');
  aValue := aField.GetValue(Sender);
  Show (aValue.AsInteger.ToString);
end;
```

## 调用方法

新的扩展 RTTI 不仅让你访问值和字段，还提供了一种简化的方法来调用方法。在这种情况下，你需要为方法的每个参数定义一个 TValue 元素。有一个全局 Invoke 函数，你可以调用它来执行方法：

```pascal
function Invoke(CodeAddress: Pointer; const Args: TArray<TValue>;
  CallingConvention: TCallConv; AResultType: PTypeInfo): TValue;
```

作为更好的替代方案，TRttiMethod 类中有一个简化的 Invoke 重载方法：

```pascal
function Invoke(Instance: TObject;
  const Args: array of TValue; overload;
```

使用这种第二种简化形式调用方法的两个示例（一个返回值，第二个需要参数）是 rttiAccess 应用程序项目的一部分，如下所示：

```pascal
var
  context: TRttiContext;
  aType: TRttiType;
  aMethod: TRttiMethod;
  theValues: array of TValue;
  aValue: TValue;
begin
  aType := context.GetType(TButton);
  aMethod := aType.GetMethod('ToString');
  theValues := [];
  aValue := aMethod.Invoke(Sender, theValues);
  Show(aValue.AsString);
  aType := context.GetType(TForm1);
  aMethod := aType.GetMethod('Show');
  SetLength(theValues, 1);
  theValues[0] := aValue;
  aMethod.Invoke(Self, theValues);
end;
```

## 使用属性

本章第一部分让你很好地掌握了 Object Pascal 编译器生成的扩展 RTTI 以及新 rtti 单元引入的 RTTI 访问功能。在本章第二部分，我们终于可以关注引入整个架构的关键原因之一：定义自定义属性并以特定方式扩展编译器生成的 RTTI 的可能性。我们将从相当抽象的角度来看待这项技术，然后通过查看实际示例，重点介绍这对 Object Pascal 来说是一个重要进步的原因。

## 什么是属性？

属性（在 Object Pascal 或 C# 术语中）或注解（在 Java 术语中）是你可以添加到源代码中的注释或指示，将其应用于类型、字段、方法或属性，编译器会将其嵌入程序中。这通常用方括号表示，如下所示：

```pascal
type
  [MyAttribute]
  TMyClass = class
  ...
```

通过在开发工具的设计时或在最终应用程序的运行时读取此信息，程序可以根据找到的值更改其行为。

通常，属性不用于更改对象类的实际核心功能，而是让这些类指定它们可以参与的进一步机制。将类声明为可序列化不会以任何方式影响其代码，但会让序列化代码知道它可以对该类进行操作以及如何操作（如果你在属性旁边提供进一步信息，或标记类字段或属性的进一步属性）。

这正是原始且有限的 RTTI 在 Object Pascal 内部使用的方式。标记为公开的属性可以显示在对象检查器中，流式传输到 DFM 文件，并在运行时访问。属性打开了这种机制，使其变得更加灵活和强大。它们也更复杂，容易滥用，就像任何强大的语言特性一样。我的意思是，不要扔掉你所知道的关于面向对象编程的所有好东西来拥抱这个新模型，而是将两者相辅相成。

