

```
TIntMethod = procedure (n: Integer) of object;
```

## 匿名方法变量

一旦你有了匿名方法类型，在最简单的情况下，可以声明此类型的变量，赋予一个类型兼容的匿名方法，并通过变量调用该方法。

```
procedure TFormAnonymousFirst.btnSimpleVarClick(
  Sender: TObject);
var
  anIntProc: TIntProc;
begin
  anIntProc :=
    procedure (n: Integer)
    begin
      Memo1.Lines.Add (IntToStr (n));
    end;
  anIntProc (22);
end;
```

注意为变量赋予带有内联代码的实际过程所使用的语法。

## 匿名方法参数

作为一个更有趣的例子（语法甚至更令人惊讶），我们可以将匿名方法作为参数传递给函数。假设你有一个接受匿名方法参数的函数：

```
procedure callTwice (value: Integer;
  anIntProc: TIntProc);
begin
  anIntProc (value);
  Inc (value);
  anIntProc (value);
end;
```

该函数会用两个连续的整数值（即传入的参数和紧随其后的值）分别调用两次作为参数传递的方法。你通过向函数传递一个实际的匿名方法来调用它，其中包含直接内联的代码，看起来令人惊讶：

```
procedure TFormAnonymousFirst.btnProcParamClick(
  Sender: TObject);
begin
  CallTwice (48,
    procedure (n: Integer)
    begin
      Show (IntToHex (n, 4));
    end;
  CallTwice (100,
    procedure (n: Integer)
    begin
      Show (FloatToStr(sqrt(n)));
    end,
  end;
```

从语法角度来看，请注意作为参数传递的过程位于括号内，且不以分号结尾。该代码的实际效果是分别用48和49调用IntToHex，并对100和101的平方根调用FloatToStr，产生以下输出：

```
0030
0031
10
10.0498756211209
```

## 使用局部变量

我们本可以使用方法指针实现相同的效果，尽管语法不同且可读性较差。使匿名方法明显不同的是它们引用调用方法局部变量的方式。请考虑以下代码：

```
procedure TFormAnonymousFirst.btnLocalValClick(
  Sender: TObject);
var
  aNumber: Integer;
begin
  aNumber := 0;
  CallTwice (10,
    procedure (n: Integer)
    begin
      Inc (aNumber, n);
      Show (IntToStr (aNumber));
    end;
  end;
```

这里，仍然传递给callTwice过程的方法使用了局部参数n，但也使用了调用它的上下文中的局部变量aNumber。效果如何？匿名方法的两次调用将修改局部变量，向其中添加参数，第一次是10，第二次是11。aNumber的最终值将是21。

## 扩展局部变量的生命周期

前一个示例展示了一个有趣的效果，但在一系列嵌套函数调用中，你可以使用局部变量这一事实并不那么令人惊讶。然而，匿名方法的强大之处在于它们可以使用局部变量，并且可以将其生命周期延长至需要时为止。一个示例比冗长的解释更能说明问题。

> 从稍微技术性的角度来看，匿名方法在创建时会将其使用的变量和参数复制到堆中，并保持它们存活，只要特定的匿名方法实例存在即可。

我使用类完成向AnonymousFirst应用程序项目的TFormAnonymousFirst窗体类添加了一个匿名方法指针类型的属性（实际上，就是我在项目所有代码中使用的同一种匿名方法指针类型）：

```
private
  FAnonMeth: TIntProc;
public
  procedure SetAnonMeth(const Value: TIntProc);
  property AnonMeth: TIntProc
    read FAnonMeth write SetAnonMeth;
end;
```

然后我在程序窗体上添加了两个按钮。第一个按钮将属性保存为一个使用局部变量的匿名方法（大致类似于之前的btnLocalValClick方法）：

```
procedure TFormAnonymousFirst.btnStoreClick(
  Sender: TObject);
var
  aNumber: Integer;
begin
  aNumber := 3;
  AnonMeth :=
    procedure (n: Integer)
    begin
      Inc (aNumber, n);
      Show (IntToStr (aNumber));
    end;
end;
```

当此方法执行时，匿名方法不会被执行，只会被存储。局部变量aNumber被初始化为3，未被修改，随着方法终止而超出局部作用域并被释放。至少，这是你从标准Object Pascal代码中所期望的。

我为这个特定步骤添加到窗体上的第二个按钮会调用存储在AnonMeth属性中的匿名方法：

```
procedure TFormAnonymousFirst.btnCallClick(Sender: TObject);
begin
  if Assigned (AnonMeth) then
    begin
      CallTwice (2, AnonMeth);
    end;
  end;
```

当此代码执行时，它会调用一个匿名方法，该方法使用一个不再位于堆栈上的方法的局部变量aNumber。然而，由于匿名方法会捕获其执行上下文，该变量仍然存在，并且只要该匿名方法的给定实例（即对该方法的引用）存在，就可以使用它。

作为进一步的证明，请执行以下操作。按一次Store按钮，按两次Call按钮，你会看到正在使用同一个被捕获的变量：

```
5
8
10
13
```

注意 之所以出现这个序列，是因为值从3开始，每次调用CallTwice都会先将其参数（即2）传递给匿名方法，然后在递增后再次传递（即第二次传递3）。

现在再按一次Store按钮，然后再按一次Call按钮。会发生什么？为什么局部变量的值被重置了？通过赋予一个新的匿名方法实例，旧的匿名方法（连同其自身的执行上下文）被删除，并捕获一个新的执行上下文，其中包括局部变量的一个新实例。完整的序列 Store – Call – Call – Store – Call 产生：

```
5
8
10
13
15
8
```

正是这种行为的含义（类似于其他一些语言所做的），使匿名方法成为一种极其强大的语言特性，你可以使用它来实现过去根本不可能实现的事情。

## 匿名方法的幕后实现

如果变量捕获特性是匿名方法中最相关的特性之一，那么在我们关注一些实际示例之前，还有几种值得探讨的技术。不过，如果你是匿名方法的新手，可能希望跳过这个相当高级的章节，并在第二次阅读时再回来。

### （可能）缺失的括号

请注意，在上面的代码中，我使用AnonMeth符号来引用匿名方法，而不是调用它。要调用它，我应该输入：

```
AnonMeth (2);
```

区别很明显；我需要传递一个适当的参数来调用该方法。对于无参数的匿名方法，事情会稍微令人困惑一些。如果你声明：

```
type
TAnyProc = reference to procedure;
var
AnyProc: TAnyProc;
```

对AnyProc的调用后面必须跟空括号，否则编译器会认为你试图获取该方法（其地址）而不是调用它：

```
AnyProc ();
```

当你调用一个返回匿名方法的函数时，也会发生类似的情况，如下面取自通常的AnonymousFirst应用程序项目的示例所示：

```
function GetShowMethod: TIntProc;
var
x: Integer;
begin
x := Random (100);
ShowMessage ('New x is ' + IntToStr (x));
Result :=
procedure (n: Integer)
begin
x := x + n;
ShowMessage (IntToStr (x));
end;
end;
```

现在问题是，如何调用它？如果你简单地调用

```
GetShowMethod;
```

它可以编译和执行，但它所做的只是调用匿名方法赋值代码，丢弃函数返回的匿名方法。

如何调用实际的匿名方法并向其传递参数？一个选项是使用临时匿名方法变量：

```
var
  ip: TIntProc;
begin
  ip := GetShowMethod();
  ip (3);
end;
```

请注意，在这种情况下，GetShowMethod调用后面的括号。如果你省略它们（这是标准的Pascal做法），你会得到以下错误：

```
E2010 Incompatible types: 'TIntProc' and 'Procedure'
```

没有括号，编译器会认为你想要将GetShowMethod函数本身，而不是其结果，赋值给ip方法指针。不过，在这种情况下使用临时变量可能不是最佳选择，因为它会使代码变得不自然地复杂。一个简单的调用

```
GetShowMethod(3);
```

无法编译，因为你不能向该方法传递参数。你需要在第一次调用中添加空括号，并向生成的匿名方法添加Integer参数。奇怪的是，你可以写：

```
GetShowMethod(3);
```

另一种解决方案是使用匿名方法的内部实现，并调用编译器添加的低级Invoke方法（在这种情况下，你可以省略空括号）：

```
GetShowMethod.Invoke (3);
```

## 匿名方法实现

这个Invoke方法是什么？匿名方法实现的幕后发生了什么？编译器为匿名方法生成的实际代码基于接口，包含一个名为Invoke的单个调用方法，加上通常的引用计数支持（这对于确定匿名方法及其捕获的上下文的生命周期很有用）。

如果你使用代码完成，可以在编辑器中看到这些接口方法，如图15.1所示。

