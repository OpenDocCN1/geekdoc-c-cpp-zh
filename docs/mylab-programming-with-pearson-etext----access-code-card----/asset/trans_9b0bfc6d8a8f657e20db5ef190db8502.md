

（即，对象）类 GradeBook 包含该类的每个数据成员——如果有两个 GradeBook 对象，每个对象都有自己的 courseName（每个对象一个），如图 3.7 所示。将 courseName 设为数据成员的好处是，类的所有成员函数都可以操作类定义中出现的任何数据成员（在此例中为 courseName）。

## 访问说明符 public 和 private

大多数数据成员声明出现在访问说明符 **private** 之后。在访问说明符 **private** 之后（以及下一个访问说明符之前，如果存在的话）声明的变量或函数，只能由声明它们的类的成员函数访问（或者由该类的“友元”访问，如第 9 章所示）。因此，数据成员 courseName 只能在类 GradeBook 的成员函数 setCourseName、getCourseName 和 displayMessage 中使用（或者由该类的“友元”访问，如果存在的话）。

**错误预防提示 3.1**
将类的数据成员设为 private 而将类的成员函数设为 public 有助于调试，因为数据操作问题被定位到类的成员函数或类的友元中。

**常见编程错误 3.2**
非特定类成员（或该类友元）的函数尝试访问该类的 private 成员是一个编译错误。

类成员的默认访问权限为 private，因此类头之后、第一个访问说明符之前的所有成员（如果存在）都是 private。访问说明符 public 和 private 可以重复，但这没有必要且可能令人困惑。

使用访问说明符 private 声明数据成员称为 **数据隐藏**。当程序创建一个 GradeBook 对象时，数据成员 courseName 被封装（隐藏）在对象中，并且只能由对象所在类的成员函数访问。在类 GradeBook 中，成员函数 setCourseName 和 getCourseName 直接操作数据成员 courseName。

## 成员函数 setCourseName 和 getCourseName

成员函数 setCourseName（第 14–17 行）在完成任务时不返回任何数据，因此其返回类型为 void。该成员函数接收一个参数——name——它表示将作为参数传递给它的课程名称（如 main 第 50 行所示）。第 16 行将 name 赋给数据成员 courseName，从而修改对象——出于此原因，我们**不**将 setCourseName 声明为 const。在本示例中，setCourseName 不验证 name——即，该函数不检查课程名称是否符合特定格式或遵循关于“有效”课程名称外观的任何其他规则。例如，假设一所大学只能打印包含 25 个字符或更少的课程名称的学生成绩单。在这种情况下，我们可能希望类 GradeBook 确保其数据成员 courseName 永远不超过 25 个字符。我们将在 3.8 节讨论验证。

成员函数 getCourseName（第 20–23 行）返回特定 GradeBook 对象的 courseName，而不修改对象——出于此原因，我们将 getCourseName 声明为 const。该成员函数具有空参数列表，因此不需要额外数据来执行其任务。该函数指定返回一个 string。当指定非 void 返回类型的函数被调用并完成任务时，该函数使用 **return 语句**（如第 22 行所示）向其调用函数 **返回结果**。例如，当你去自动柜员机（ATM）并请求账户余额时，你期望 ATM 给你一个表示余额的值。同样，当语句在 GradeBook 对象上调用成员函数 getCourseName 时，该语句期望接收 GradeBook 的课程名称（在此例中为 string，由函数的返回类型指定）。

```
result = square( 2 );
```

从函数 square 返回 4 并将值 4 赋给变量 result。如果你有一个返回三个整数参数中最大值的函数 maximum，则语句

```
biggest = maximum( 27, 114, 51 );
```

从函数 maximum 返回 114 并将此值赋给变量 biggest。

第 16 行和第 22 行的语句都使用变量 courseName（第 34 行），尽管它未在任何成员函数中声明。我们可以这样做是因为 courseName 是类的 **数据成员**，而数据成员可从类的成员函数中访问。

## 成员函数 displayMessage

成员函数 displayMessage（第 26–32 行）在完成任务时 _不_ 返回任何数据，因此其返回类型是 **void**。该函数 _不_ 接收参数，因此其参数列表为空。第 30–31 行输出一条包含数据成员 courseName 值的欢迎消息。第 30 行调用成员函数 getCourseName 以获取 courseName 的值。成员函数 displayMessage 也可以直接访问数据成员 courseName，就像成员函数 setCourseName 和 getCourseName 所做的那样。我们将很快解释，从软件工程角度来看，调用成员函数 getCourseName 以获取 courseName 的值更可取。

## 测试类 GradeBook

main 函数（第 38–54 行）创建一个类 GradeBook 的对象并使用其每个成员函数。第 41 行创建一个名为 myGradeBook 的 GradeBook 对象。第 44–45 行通过调用对象的 getCourseName 成员函数显示初始课程名称。输出的第一行不显示课程名称，因为对象的 courseName 数据成员（即，一个 string）最初为空——默认情况下，string 的初始值是所谓的 **空字符串**，即不包含任何字符的字符串。显示空字符串时，屏幕上不会出现任何内容。

第 48 行提示用户输入课程名称。局部 string 变量 nameOfCourse（在第 40 行声明）被设置为用户输入的课程名称，该名称通过调用 **getline** 函数（第 49 行）获得。第 50 行调用对象 myGradeBook 的 setCourseName 成员函数，并将 nameOfCourse 作为参数提供给该函数。调用函数时，参数的值被复制到成员函数 setCourseName 的参数 name（第 14 行）。然后将参数的值赋给数据成员 courseName（第 16 行）。第 52 行跳过一行；然后第 53 行调用对象 myGradeBook 的 displayMessage 成员函数以显示包含课程名称的欢迎消息。

## 带有 Set 和 Get 函数的软件工程

类的 private 数据成员只能由该类的成员函数操作（也可以由该类的“友元”操作，如第 9 章所示）。因此，对象的客户端——即，从对象外部调用对象成员函数的任何语句——会调用类的 public 成员函数，以请求类为特定对象提供的服务。这就是为什么函数 main 中的语句在 GradeBook 对象上调用成员函数 setCourseName、getCourseName 和 displayMessage。类通常提供 public 成员函数，以允许类的客户端设置（即，赋值）或获取（即，获得值）private 数据成员。这些成员函数名称不必以 set 或 get 开头，但这种命名约定很常见。在本示例中，设置 courseName 数据成员的成员函数称为 setCourseName，获取 courseName 数据成员值的成员函数称为 getCourseName。Set 函数有时称为 mutators（因为它们会改变值），get 函数也称为 accessors（因为它们访问值）。

请记住，使用访问说明符 private 声明数据成员强制实施数据隐藏。提供 public set 和 get 函数允许类的客户端访问隐藏数据，但只能间接访问。客户端知道它正在尝试修改或获取对象的数据，但客户端不知道对象如何执行这些操作。在某些情况下，类可能以一种方式在内部表示一段数据，但以不同的方式将该数据暴露给客户端。例如，假设 Clock 类将一天中的时间表示为一个 private int 数据成员，该成员存储自午夜以来的秒数。但是，当客户端调用 Clock 对象的 getTime 成员函数时，对象可以以“HH:MM:SS”格式的字符串返回带有小时、分钟和秒的时间。同样，假设 Clock 类提供一个名为 setTime 的 set 函数，该函数采用“HH:MM:SS”格式的 string 参数。使用第 21 章介绍的 string 功能，setTime 函数可以将此字符串转换为秒数，该函数将秒数存储在其 private 数据成员中。set 函数还可以检查它接收的值是否表示有效时间（例如，“12:30:45”有效，但“42:85:70”无效）。set 和 get 函数允许客户端与对象交互，但对象的 private 数据仍安全地封装（即，隐藏）在对象本身中。

类的 set 和 get 函数也应由类内的其他成员函数用于操作类的 private 数据，尽管这些成员函数可以直接访问 private 数据。在图 3.5 中，成员函数 setCourseName 和 getCourseName 是 public 成员函数，因此它们对类的客户端以及类本身都可访问。成员函数 displayMessage 调用成员函数 getCourseName 以获取数据成员 courseName 的值用于显示目的，尽管 displayMessage 可以直接访问 courseName——通过其 get 函数访问数据成员会创建一个更好、更健壮的类（即，更易于维护且不太可能出错的类）。如果我们决定以某种方式更改数据成员 courseName，则 displayMessage 定义不需要修改——只有直接操作该数据成员的 get 和 set 函数的函数体才需要更改。例如，假设我们想将课程名称表示为两个独立的数据成员——courseNumber（例如，“CS101”）和 courseTitle（例如，“Introduction to C++ Programming”）。成员函数 displayMessage 仍可以对成员函数 getCourseName 发出单个调用，以获取作为欢迎消息一部分显示的完整课程名称。在这种情况下，getCourseName 需要构建并返回一个包含

