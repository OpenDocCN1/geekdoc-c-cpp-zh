

这调用了一个与我们之前看到的相同的方法，并产生以下输出：

```
Message: A third
ToString: A third
Another
Hello
BaseException Message: Hello
InnerException Message: Another
```

这一次，BaseException 属性和 InnerException 属性引用不同的对象，ToString 的输出跨越三行。

## 拦截异常

Object Pascal 语言原始异常处理系统随时间添加的另一项高级功能是该方法：

```
procedure RaisingException(P: PExceptionRecord); virtual;
```

根据源代码文档：

> 此虚函数将在即将引发此异常之前被调用。在外部异常的情况下，这在对象创建后不久被调用，因为“引发”条件已经在进行中。

Exception 类中该函数的实现管理内部异常（通过调用内部的 SetInnerException），这可能解释了它最初被引入的原因，与内部异常机制同时引入。

无论如何，既然我们现在有了这个功能，就可以利用它。事实上，通过重写此方法，我们有一个始终被调用的单一后创建函数，无论使用哪个构造函数来创建异常。换句话说，您可以避免定义异常类的自定义构造函数，并让用户调用基础 Exception 类的多个构造函数之一，同时仍然具有自定义行为。例如，您可以记录给定类（或子类）的任何异常。

这是一个自定义异常类（在 AdvancedExcept 应用程序项目中再次定义），它重写了 RaisingException 方法：

```
type
  ECustomException = class (Exception)
  protected
    procedure RaisingException(
      P: PExceptionRecord); override;
  end;
```

```
procedure ECustomException.RaisingException(P: PExceptionRecord);
begin
  // log exception information
  FormExceptions.Show('Exception Addr: ' + IntToHex (
    Integer(P.ExceptionAddress), 8));
  FormExceptions.Show('Exception Mess: ' + Message);
  // modify the message
  Message := Message + ' (filtered)';
  // standard processing
  inherited;
end;
```

此方法实现的作用是记录有关异常的一些信息，修改异常消息，然后调用基类的标准处理（这是嵌套异常机制正常工作所必需的）。该方法在异常对象创建后但异常引发之前被调用。这一点可以从 Show 调用产生的输出在异常被调试器捕获之前生成中看出！同样，如果您在 RaisingException 方法中设置断点，调试器将在捕获异常之前在那里停止。

同样，嵌套异常和这种拦截机制在应用程序代码中不常用，因为它们更多是面向库和组件开发人员的语言特性。

## 10: 属性和事件

在过去三章中，我介绍了 Object Pascal 中 OOP 的基础知识，解释了这些概念，并展示了大多数面向对象语言中可用的功能是如何具体实现的。自 Delphi 早期以来，Object Pascal 语言就是一种完全面向对象的语言，但具有特定的 *风格*。事实上，它还充当了基于组件的可视化开发工具的语言。

这些并非互不相关的功能：对这种开发模型的支持基于一些核心语言特性，例如属性和事件，这些特性最初是在 Object Pascal 中引入的，早于任何其他语言，后来被少数几种 OOP 语言部分复制。例如，属性可以在 Java 和 C# 等语言中找到，但它们确实直接源自 Object Pascal……虽然我个人更喜欢原始实现，我稍后会解释。

Object Pascal 支持快速应用开发（RAD）和可视化编程的能力，是属性、published 访问说明符、事件、组件概念以及本章中介绍的其他一些想法的原因。

### 定义属性

什么是属性？属性可以描述为允许您访问和修改对象状态的标识符，可能通过副作用影响其行为。在 Object Pascal 中，属性通过字段或方法抽象和隐藏数据访问，使其成为封装的主要实现。描述属性的一种方式是“封装到极致”。

从技术上讲，属性是带有数据类型的标识符，它使用某些读取和写入说明符映射到实际数据。与 Java 或 C# 不同，在 Object Pascal 中，读取和写入说明符可以是 getter 或 setter 方法，也可以直接是字段。

例如，以下是使用常见方法（从字段读取，使用方法写入）为日期对象定义属性的示例：

```
private
  FMonth: Integer;
  procedure SetMonth(Value: Integer);
public
  property Month: Integer read FMonth write SetMonth;
```

要访问 Month 属性的值，此代码必须读取私有字段 FMonth 的值，而要更改值，它会调用 SetMonth 方法。更改值的代码（仅针对负值进行保护）可能如下所示：

```
procedure TDate.SetMonth (Value: Integer);
begin
  if value <= 0 then
    FMonth := 1
  else
    FMonth := Value;
end;
```

请注意，字段和属性的数据类型必须完全匹配（如果存在差异，可以使用简单的方法进行转换）；同样，setter 过程的单个参数类型或 getter 函数的返回值必须与属性类型完全匹配。

可能存在不同的组合（例如，我们也可以使用方法读取值，或在写入指令中直接更改字段），但使用方法更改属性值是最常见的。以下是同一属性的一些替代实现：

```
property Month: Integer read GetMonth write SetMonth;
property Month: Integer read FMonth write FMonth;
```

注意 编写访问属性的代码时，重要的是要意识到可能会调用方法。问题是，其中一些方法执行需要一些时间；它们还可能产生许多副作用，通常包括屏幕上控件的（缓慢）重绘。尽管属性的副作用很少被记录，但您应该意识到它们的存在，尤其是在尝试优化代码时。

属性的写入指令也可以省略，从而使属性成为只读属性：property Month: Integer read GetMonth;
从技术上讲，您也可以省略读取指令并定义一个只写属性，但这通常意义不大，而且非常少见。

### 与其他编程语言相比的属性

现在如果将此与 Java 或 C# 进行比较，在两种语言中，属性都映射到方法，但前者具有隐式映射（属性基本上是一种约定），而后者具有类似于 Object Pascal 的显式映射，即使仅映射到方法：

```
// properties in Java language
private int mMonth;
public int getMonth() { return mMonth; }
public void setMonth(int value) {
if (value <= 0)
mMonth = 1;
else
mMonth = value;
}
int s = date.getMonth();
date.setMonth(s+1);
// properties in C# language
private int mMonth;
public int mMonth {
get { return mMonth; }
set
if (value <= 0)
mMonth = 1;
else
mMonth = value;
}
}
date.Month++;
```

我并非想深入讨论各种编程语言中属性的相对优点，但正如我在本章介绍中提到的，我认为明确定义属性是一个有用的想法，而且将属性映射到字段而无需方法的额外负担所获得的进一步抽象层级也是一个非常好的补充。这就是为什么我更喜欢 Object Pascal 对属性的实现，而不是其他方案。

属性是一种非常可靠的 OOP 机制，是封装理念的非常周密的应用。本质上，您有一个名称，它隐藏了访问类信息的实现方式（无论是直接访问数据还是调用方法）。

事实上，使用属性，您最终会得到一个不太可能更改的接口。同时，如果您只想允许用户访问类中的某些字段，您可以轻松地将这些字段封装为属性，而不是将它们设为公共。您不需要编写更多代码（编写简单的 Get 和 Set 方法非常无聊），并且您仍然可以更改类的实现。即使您将直接数据访问替换为基于方法的访问，也根本不需要更改使用这些属性的源代码。您只需要重新编译它。可以将此视为将封装概念提升到最大程度！

注意 您可能会问，如果属性定义为直接访问私有变量，这是否消除了封装的一个优势？用户无法免受私有变量数据类型变化的影响，而使用 getter 和 setter 则可以。但是，鉴于用户将通过属性访问数据，类开发人员可以随时更改底层数据类型并引入 getter 和 setter，而不会影响使用它的代码。这就是为什么我称其为“封装到极致”。另一方面，这体现了 Object Pascal 的务实一面，即它允许程序员在适合情况时选择更简单的方式（以及快速的代码执行），并在需要时平稳过渡到“正规 OOP”方式。

不过，在 Object Pascal 中使用属性有一个注意事项。您通常可以为属性赋值或读取它，并且可以在表达式中自由使用属性。但是，您不能将属性作为引用参数传递给过程或方法。这是因为属性不是内存位置而是抽象，因此不能用作引用（var）参数。例如，与 C# 不同，您不能在属性上调用 Inc。

