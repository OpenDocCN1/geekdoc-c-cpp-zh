

class operator Implicit(smart: TSmartPointer <T>): T;
property value: T read GetValue;
end;

本节中提到的完整代码和一些用法模式位于 SmartPointers 项目中。现在，我并不主张经常使用这种类型的代码，而是更标准的内存管理技术。本书这一节的原因是为了突出 Object Pascal 的深度，这使得可以编写一些非常复杂和强大的代码，例如本节中解释的智能指针实现。

## 带泛型的协变返回类型

一般来说，在 Object Pascal（以及大多数其他静态面向对象语言）中，一个方法可以返回一个类的对象，但你不能在派生类中将其重写为返回派生类对象。这种相当常见的做法称为“协变返回类型”，并由 C++ 等一些语言显式支持。

## 关于动物、狗和猫

从编码角度来看，如果 TDog 继承自 TAnimal，我希望拥有以下方法：

```
function TAnimal.Get (name: string): TAnimal;
function TDog.Get (name: string): TDog;
```

然而，在 Object Pascal 中，你不能拥有返回值不同的虚函数，也不能仅基于返回类型进行重载，只能在使用不同参数时进行重载。让我展示一个简单演示的完整代码。涉及的三个类如下：

```
type
TAnimal = class
private
FName: string;
procedure SetName(const Value: string);
public
property Name: string read FName write SetName;
public
class function Get (const aName: string): TAnimal;
function ToString: string; override;
end;

TDog = class (TAnimal)
end;
TCat = class (TAnimal)
end;
```

一旦你注意到类函数实际上用于创建新对象（内部调用构造函数），这两个方法的实现就非常简单。原因是我不想直接创建构造函数，这是一种更通用的技术，其中一个类的方法可以创建其他类（或类层次结构）的对象。代码如下：

```
class function TAnimal.Get(const aName: string): TAnimal;
begin
  Result := Create;
  Result.fName := aName;
end;
function TAnimal.ToString: string;
begin
  Result := 'This ' + Copy (ClassName, 2, maxint) +
    ' is called ' + FName;
end;
```

现在我们可以通过编写以下代码来使用该类，但我不太喜欢这种做法，因为我们需要将结果强制转换回适当的类型：

```
var
  aCat: TCat;
begin
  aCat := TCat.Get('Matisse') as TCat;
  Memo1.Lines.Add (aCat.ToString);
  aCat.Free;
```

同样，我希望能够将 TCat.Get 返回的值赋给 TCat 类的引用，而无需显式转换。我们该如何做到呢？

## 具有泛型结果的方法

结果表明，泛型可以帮助我们解决这个问题。不是泛型类型（这是最常用的泛型形式），而是针对非泛型类型的泛型方法（本章前面已讨论过）。我可以添加到 Animal 类的是一个带泛型类型参数的方法，例如：

```
class function GetAs<T: class> (const aName: string): T;
```

此方法需要一个泛型类型参数，该参数必须是类（或实例类型），并返回该类型的对象。示例实现如下：

```
class function TAnimal.GetAs<T>(const aName: string): T;
var
res: TAnimal;
begin
  res := Get (aName);
  if res.InheritsFrom (T) then
    Result := T(res)
  else
    Result := nil;
end;
```

现在我们可以创建一个实例并使用它，省略 *as* 转换，尽管我们仍然需要将类型作为参数传递：

```
var
  aDog: TDog;
begin
  aDog := TDog.GetAs<TDog>('Pluto');
  Memo1.Lines.Add (aDog.ToString);
  aDog.Free;
```

## 返回不同类的派生对象

当返回同一类的对象时，可以使用构造函数来替换此代码。但使用泛型来获取协变返回类型实际上更加灵活。事实上，我们可以使用它来返回不同类或类层次结构的对象：

```
type
  TAnimalShop = class
    class function GetAs<T: TAnimal, constructor> (
      const aName: string): T;
    end;
```

> 这样的类用于创建不同类的对象（或多个对象，具体取决于参数或状态），通常被称为“类工厂”。

现在我们可以使用特定的类构造函数（在类本身中这是不可能的），并且必须指定构造函数约束，以便能够在泛型方法内部创建给定类的对象：

```
class function TAnimalShop.GetAs<T>(const aName: string): T;
var
  res: TAnimal;
begin
  res := T.Create;
  res.Name := aName;
  if res.InheritsFrom (T) then
    Result := T(res)
else
    Result := nil;
end;
```

请注意，现在在调用时不需要重复两次类类型：

```
aDog := TAnimalShop.GetAs<TDog>('Pluto');
```

## 15: 匿名方法

Object Pascal 语言同时包含过程类型（即声明过程和函数指针的类型）和方法指针（即声明方法指针的类型）。

注意 如果您想了解更多信息，过程类型在第 4 章中有所介绍，而事件和方法指针类型在第 10 章中有所描述。

虽然您可能很少直接使用它们，但这些是每个开发者都会使用的 Object Pascal 关键特性。事实上，方法指针类型是组件和可视控件中事件处理程序的基础：每次您声明一个事件处理程序时，即使是简单的 `Button1Click`，您实际上也在声明一个方法，该方法将使用方法指针连接到一个事件（在此例中为 `OnClick` 事件）。

匿名方法通过允许您将方法的实际代码作为参数传递（而不是定义在其他地方的方法名称）来扩展此功能。不过，这并非唯一的区别。使匿名方法与其他技术截然不同的是它们管理局部变量生命周期的方式。

上述定义与许多其他语言（例如 JavaScript）中称为闭包的功能相匹配。如果 Object Pascal 的匿名方法实际上是闭包，那么该语言为何使用不同的术语来指代它们呢？原因在于不同语言使用这两个术语，而 Embarcadero 生产的 C++ 编译器将 Object Pascal 称为事件处理程序的功能称为 closures（因此，如果同一个名称对应不同的功能，将会令人困惑）。

匿名方法以不同形式和不同名称在许多编程语言中存在多年，尤其是动态语言。我曾在 JavaScript 中广泛使用过闭包，特别是 jQuery 库和 AJAX 调用。C# 中对应的功能称为匿名委托。

但在此我不想花太多时间比较各种编程语言中的闭包及相关技术，而是想详细描述它们在 Object Pascal 中的工作原理。

**注意** 从非常高的角度来看，泛型允许针对类型参数化代码，匿名方法允许针对方法参数化代码。

## 匿名方法的语法和语义

Object Pascal 中的匿名方法是一种机制，用于*在表达式上下文中创建方法值*。这是一个相当晦涩的定义，但相当精确，因为它强调了与方法指针的关键区别，即*表达式上下文*。不过，在进入此话题之前，让我从一个非常简单的代码示例开始（该示例包含在 `AnonymFirst` 应用程序项目中，与本节中大部分其他代码片段一起）。

这是匿名方法类型的声明，由于 Object Pascal 是一种强类型语言，因此你需要提供此声明：

```
type
TIntProc = reference to procedure (n: Integer);
```

这与方法引用类型的区别仅在于声明中使用的关键字：

```
type
```

