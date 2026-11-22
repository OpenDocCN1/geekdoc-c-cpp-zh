

语言语法提供了一种单一机制，即函数，在 C 语言中，过程是一个返回 void（或空）结果的函数。

这两种例程都可以拥有指定数据类型的多个参数。稍后我们将看到，过程和函数也是类方法的基础，在这种情况下，两种形式之间的区别依然存在。事实上，与 C、C++、Java、C# 或 JavaScript 不同，在声明函数或方法时，你需要使用这两个关键字之一。

实际上，即使有两个独立的关键字，函数和过程之间的区别也非常有限；你可以调用一个函数来执行某些工作，然后忽略结果（这可能是一个可选的错误代码或类似的东西），或者你可以调用一个过程，它通过参数之一返回结果（关于引用参数将在本章后面详细介绍）。

以下是使用 Object Pascal 语言语法定义的过程示例，它使用特定的 procedure 关键字，并属于 FunctionTest 项目：

```
procedure Hello;
begin
  Show ('Hello world!');
end;
```

作为比较，以下是使用 C 语言语法编写的相同函数，它没有关键字，即使没有参数也需要括号，并且具有 void 或空返回值以表示无结果：

```
void Hello ()
{
  Show ("Hello world!");
};
```

事实上，在 C 语言语法中，过程和函数没有区别。而在 Pascal 语言语法中，函数有特定的关键字，并且必须有返回值（或返回类型）。

**注意** Object Pascal 与其他语言之间还有一个非常具体的语法差异，即在定义中，函数或过程签名末尾（在 begin 关键字之前）存在分号。

指示函数调用结果有两种方式：将值赋给函数名或使用 Result 关键字：

```
// classic style
function doubleOld (value: Integer) : Integer;
begin
  DoubleOld := value * 2;
end;
```

```
// modern alternative
function Double (Value: Integer) : Integer;
begin
  Result := Value * 2;
end;
```

**注意** 与经典 Pascal 语言语法不同，Object Pascal 实际上有三种方式来指示函数的结果，包括本章“带结果退出”部分讨论的 Exit 机制。

使用 Result 而不是函数名来赋予函数返回值是最常见的语法，并倾向于使代码更易读。使用函数名是经典的 Pascal 记法，现在很少使用。

再次作比较，相同的函数可以使用 C 语言语法编写如下：

```
int double (int value)
{
  return value * 2;
};
```

如果这是定义这些例程的方式，那么调用语法相对简单直接，即输入标识符，后跟括号内的参数。在没有参数的情况下，可以省略空括号（同样，这与基于 C 语法的语言不同）。此代码片段及随后的几个片段属于本章的 FunctionsTest 项目：

```
// call the procedure
hello;
// call the function
X := Double (100);
Y := Double (X);
Show (Y.ToString);
```

这是我介绍的代码封装概念。当你调用 Double 函数时，不需要知道用于实现它的算法。如果你后来发现了一种更好的数字加倍方法，可以轻松更改函数的代码，但调用代码将保持不变（尽管执行它可能会更快）。

同样的原则也可以应用于 Hello 过程：我们可以通过更改此过程的代码来修改程序输出，主程序代码将自动改变其效果。以下是更改过程实现代码的方法：

```
procedure Hello;
begin
  Show ('Hello world, again!');
end;
```

## 前向声明

当你需要使用任何类型的标识符时，编译器必须已经见过它，以知道该标识符指代什么。出于这个原因，你通常在使用任何例程之前提供完整的定义。但是，存在不可能这样做的情况。如果过程 A 调用过程 B，而过程 B 调用过程 A，当你开始编写代码时，你将需要调用一个编译器尚未见过其定义的例程。

在这些情况（以及许多其他情况）中，你可以声明具有特定名称和给定参数的过程或函数的存在，而不提供其实际代码。声明而不定义过程或函数的一种方法是写出其名称和参数（称为函数签名），后跟 forward 关键字：

```
procedure NewHello; forward;
```

稍后，代码应提供过程的完整定义（必须在同一个单元中），但现在可以在完全定义之前调用该过程。以下是一个示例，仅供你了解大致情况：

```
procedure DoubleHello; forward;

procedure NewHello;
begin
  if MessageDlg ('do you want a double message?',
    TMsgDlgType.mtConfirmation,
    [TMsgDlgBtn.mbYes, TMsgDlgBtn.mbNo],
    0) = mresYes then
    DoubleHello
  else
    ShowMessage ('Hello');
end;

procedure DoubleHello;
begin
  NewHello;
  NewHello;
end;
```

**注意** 前一个片段中调用的 MessageDlg 函数是在 FireMonkey 框架中询问用户确认的一种相对简单的方法（VCL 框架中也存在类似的函数）。参数是消息、对话框类型以及要显示的按钮。结果是所选按钮的标识符。

这种方法（也是 FunctionTest 应用程序项目的一部分）允许你编写互递归：DoubleHello 调用 Hello，但 Hello 也可能调用 DoubleHello。换句话说，如果你不断选择“是”按钮，程序将继续显示消息，并且每次选择“是”都会显示两次。在递归代码中，必须有一个终止递归的条件，以避免称为栈溢出的情况。

**注意** 函数调用使用栈来存储参数、返回值、局部变量等。如果函数在无限循环中不断调用自身，用于栈的内存区域（通常是由链接器确定的固定预定义大小）将通过称为栈溢出的错误终止。不用说，流行的开发者支持网站（www.stackoverflow.com）就取名于此编程错误。

虽然在 Object Pascal 中前向过程声明并不常见，但存在一种更常见的类似情况。当你在单元的 interface 部分声明过程或函数时，即使没有 forward 关键字，它也会自动被视为前向声明。实际上，你不能在单元的 interface 部分编写例程的主体。同时，你必须在同一单元中提供每个声明例程的实际实现。

## 递归函数

既然我提到了递归，并举了一个相当特殊的例子（两个过程互相调用），让我也向你展示一个经典的递归函数调用自身的示例。使用递归通常是编写循环的另一种方式。

为了举一个经典的示例，假设你想计算一个数的幂，但缺少相应的函数（当然，运行时库中可用）。你可能还记得数学知识，2 的 3 次方相当于将 2 乘以自身 3 次，即 2*2*2。

在代码中表达这一点的一种方法是编写一个执行 3 次（或指数的值）的 for 循环，并将 2（或基数的值）乘以当前总数，从 1 开始：

```
function PowerL (Base, Exp: Integer): Integer;
var
  I: Integer;
begin
  Result := 1;
  for I := 1 to Exp do
    Result := Result * Base;
end;
```

