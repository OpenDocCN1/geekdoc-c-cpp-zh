

procedure q is
x: integer;
procedure p (y: integer) is
i: integer := x;
begin
...
end p;
procedure r is
x: float;
begin
p(1);
...
end r;
begin
r;
end q;
```

图 10.13 显示了在执行 p 期间激活栈的样子。

![](img/85124354cf8e5cf8b578cdba2a298d9b_470_0.png)

图 10.13 带有 p、r 和 q 激活的运行时环境

从 p 内部如何找到 q 的 x 的非本地引用？一个想法是跟随控制链到 r 的激活记录，但这将找到 r 局部的 x。12 这将实现动态作用域而非词法作用域。要实现词法作用域，像 p 这样的过程必须维护指向其词法或定义环境的链接。此链接称为访问链接，因为它提供对非本地变量的访问。（有时访问链接也称为静态链接，因为它旨在实现词法或静态作用域。）由于 p 在 q 内部定义，p 的访问链接是定义 p 时存在的 ep，因此 p 的访问链接指向 q 的激活。现在每个激活记录都需要一个新字段，即访问链接字段，我们示例的完整环境图如图 10.14 所示。

![](img/85124354cf8e5cf8b578cdba2a298d9b_471_0.png)

图 10.14 带有访问链接的 p、r 和 q 激活的运行时环境

当块嵌套很深时，可能需要跟随多个访问链接才能找到非本地引用。例如，在 Ada 代码中

```
procedure ex is
x: ... ;
procedure p is
...
procedure q is
begin
... x ... ;
```

12 这实际上要求在执行期间维护完整的符号表，而不是用固定偏移量替换名称，因为任意调用者中名称的偏移量（甚至其存在）无法预测为任何固定偏移量。

（续）

```
end q;
begin -- p
    ...
end p;
begin -- ex
    ...
end ex;
```

要从 q 内部访问 x，需要跟随 q 激活记录中的访问链接到其定义环境（即 p 的激活记录），然后跟随 p 的访问链接到全局环境。此过程称为 **访问链**，必须跟随的访问链接数量对应于访问环境与被访问变量的定义环境之间的嵌套层级差，即 **嵌套深度**。

采用这种环境组织方式，过程的闭包（即过程代码，连同解析非本地引用的机制）会变得复杂得多，因为每次调用过程时，都必须将该过程的定义环境作为激活记录的一部分包含在内。因此，像 Ada 或 Pascal 这样的语言中的函数或过程不能仅由指向过程代码的指针来表示，还必须由由一对指针组成的闭包来表示。第一个是代码或指令指针，我们用 ip 表示。第二个是访问链接，即其定义环境的环境指针，我们用 ep 表示。我们将此闭包写为 <ep, ip>，并在后续讨论中将其用作过程的表示。

本节以一个带有嵌套过程的 Ada 程序示例及其执行过程中的环境图（图 10.15 和 10.16）结束。请注意，在图 10.16 的图中，嵌套过程 show 有两个不同的闭包，分别对应 show 被定义的两个不同的 p 激活。

```
(1) with Text_IO; use Text_IO;
(2) with Ada.Integer_Text_IO;
(3) use Ada.Integer_Text_IO;

(4) procedure Lastex is

(5) procedure p(n: integer) is

(6) procedure show is
(7) begin
(8) if n > 0 then p(n - 1);

(9) end if;

(10) put(n);
(11) new_Line;
(12) end show;
```

图 10.15 带有嵌套过程的 Ada 程序（续）

```
(13) begin -- p
(14) show;
(15) end p;
(16) begin -- lastex
(17) p(1);
(18) end lastex;
```

图 10.15 带有嵌套过程的 Ada 程序

![](img/85124354cf8e5cf8b578cdba2a298d9b_473_0.png)

图 10.16 lastex 在第二次调用 show 时的环境（图 10.15 的第 8 行）

## 10.4.3 动态计算过程和完全动态环境

图 10.16 所示类型的基于栈的运行时环境对于几乎所有具有词法作用域的块结构语言来说都完全足够。对过程使用 <ep, ip>-闭包使得该环境甚至适用于参数本身就是过程的语言，只要这些参数是值参数：传递给另一个过程的过程作为闭包（一个 <ep, ip> 对）传递，当它被调用时，其访问链接是其闭包的 ep 部分。需要这种组织的语言示例是 Ada 和 Pascal。

然而，基于栈的环境确实有其局限性，我们在第 8 节中已经提到过。例如，任何可以返回指向局部对象的指针的过程（无论是通过返回值还是通过按引用传递参数），在过程退出时都会导致悬空引用，因为该过程的激活记录将从栈中释放。这种情况的最简单示例是返回局部变量的地址，例如在 C 代码中：

```
int * dangle(void)
{
    int x;
    return &x;
}
```

赋值 addr = dangle() 现在会导致 addr 指向激活栈中不安全的位置。

然而，这种情况在 Java 中不可能发生，因为局部变量的地址不可用。Ada95 通过声明访问类型生存期规则也将此设为错误：属性 x'access 产生属于访问类型 T（即指针类型）的结果仅在 x 能够至少与 T 一样长时间存在时才被允许。因此，与上述 C 代码等效的 Ada 代码

```
type IntPtr is access Integer;

function dangle return IntPtr is
    x: Integer;
begin
    return x'access;
end dangle;
```

是非法的，因为 IntPtr 类型定义出现在相对于 x 的外部作用域中（如必须允许 dangle 的定义），因此违反了访问类型生存期规则。

然而，存在编译器无法静态检查此错误的情况（参见注释和参考文献）。在 Ada 中，执行期间仍会发生异常（Program_Error），但在 C/C++ 和少数其他语言中，此错误既不会被静态捕获也不会被动态捕获。在实践中，理解环境的程序员很容易避免此错误。

如果语言设计师希望通过允许动态创建过程来扩展语言的表达能力和灵活性，则会出现更严重的情况。也就是说，如果语言设计师允许过程通过返回值甚至引用参数从其他过程返回。这种灵活性通常在函数式语言中需要，甚至在某些面向对象语言（如 Smalltalk）中也是如此，其中方法可以动态创建。在这种情况下，过程成为一等值，这意味着其使用不适用任何“任意”限制。在这样的语言中，不能使用基于栈的环境，因为局部定义过程的闭包将有一个指向当前激活记录的 ep。如果该闭包在创建它的过程的激活之外可用，ep 将指向

不再存在的激活记录。对该过程的任何后续调用都将具有不正确的访问环境。

考虑以下示例，我们可能希望一个过程创建另一个过程。我们用 Ada95 编写此示例，因为 Ada95 具有过程类型和参数，因此可以很好地表达这种情况（此示例改编自 Abelson 和 Sussman [1996]）：

```
type WithdrawProc is
   access function (x:integer) return integer;

InsufficientFunds: exception;

function makeNewBalance (initBalance: integer)
is
   currentBalance: integer;

   function withdraw (amt: integer) return integer is
   begin
      if amt <= currentBalance then
         currentBalance := currentBalance - amt;
      else
         raise InsufficientFunds;
      end if;
      return currentBalance;
   end withdraw;

begin
   currentBalance := initBalance;
   return withdraw'access;
end makeNewBalance;
```

我们现在可能想要创建两个不同的账户用于取款，一个初始余额为 500，另一个初始余额为 100 美元：

```
withdraw1, withdraw2: WithdrawProc;

withdraw1 := makeNewBalance(500);
withdraw2 := makeNewBalance(100);
```

问题是，在基于栈的环境中，创建这两个函数的激活记录已消失：每次 makeNewBalance 返回时，makeNewBalance 的局部环境都会被释放。例如，

```
newBalance1 := withdraw1(100);
newBalance2 := withdraw2(50);
```

