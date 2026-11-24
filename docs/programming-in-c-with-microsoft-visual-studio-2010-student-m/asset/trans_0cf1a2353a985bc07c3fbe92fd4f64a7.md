

Lambda 表达式可以接受多个参数。在这种情况下，你需要指定一个用括号括起来的参数列表，如下面的代码示例所示。

```csharp
delegate int AddDelegate(int a, int b)
...
AddDelegate myAddDelegate = null;
myAddDelegate += (x, y) => x + y;
```

Lambda 表达式也可以不接受任何参数。在这种情况下，请指定一个空参数列表。下面的代码示例展示了 Visual C# 中可用的多种不同形式的 Lambda 表达式。

```csharp
// A simple expression that returns the square of its parameter.
// The type of parameter x is inferred from the context.
x => x * x

// Semantically the same as the preceding
// expression, but using a Visual C# statement block as
// a body rather than a simple expression.
x => { return x * x; }

// A simple expression that returns the value of the
// parameter divided by 2.
// The type of parameter x is stated explicitly.
(int x) => x / 2

// Calling a method.
// The expression takes no parameters.
// The expression may or may not
// return a value.
() => myObject.MyMethod(0)

// Multiple parameters; the compiler
// infers the parameter types.
// The parameter x is passed by value, so
// the effect of the ++ operation is
// local to the expression.
(x, y) => { x++; return x / y; }

// Multiple parameters
// with explicit types.
// Parameter x is passed by
// reference, so the effect of
// the ++ operation is permanent.
(ref int x, int y) => { x++; return x / y; }
```

**问题：** 在什么情况下可以省略 Lambda 表达式中参数周围的括号？

### 补充阅读

有关 Lambda 表达式的更多信息，请参阅 Lambda 表达式 (C# 编程指南) 页面 http://go.microsoft.com/fwlink/?LinkId=192957。

## Lambda 表达式中的变量作用域

- Lambda 表达式可以使用在声明时处于作用域内的任何变量
- Lambda 表达式可以定义变量

```csharp
string name; // Class level field.
...
void myMethod() {
    int count = 0;
    del += new MyDelegate(() =>
    {
        int temp = 10;
        CheckName(name);
        count++; // Do something more interesting.
    });
}
```

在 Lambda 表达式中使用外部变量可以延长其生命周期。请谨慎使用此功能！

### 关键点

定义 Lambda 表达式时，可以在该表达式的主体中定义变量。这些变量的作用域是该 Lambda 表达式。当 Lambda 表达式完成时，变量将超出作用域。未出现在 Lambda 表达式中的代码无法访问在该表达式中定义的变量。

定义 Lambda 表达式时，还可以访问该表达式外部定义的变量。但是，这些变量的生命周期会延长，直到 Lambda 表达式本身超出作用域，这可能会影响垃圾回收。

下面的代码示例展示了如何将分配给方法中委托的 Lambda 表达式使用在该方法中定义的变量。

```csharp
MyDelegate del = null;
...
void myMethod()
{
    int count = 0;
    del += new MyDelegate(() =>
    {
        count++;
        // Perform operation using count variable.
        ...
    });
}
```

在前面的代码示例中，如果 **myMethod** 方法未实例化 **del** 委托，则在方法正常完成时，count 变量将有资格进行垃圾回收。但是，如果在方法完成时存在对 **del** 委托的任何引用，则 count 变量将保留。当删除对 **del** 委托的所有引用时，垃圾回收器将标记 count 变量以进行回收。在此示例中，数据是一个占用资源很少的整数字段；但是，Lambda 表达式可以使用在定义表达式时处于作用域内的任何类型的对象。如果对象很大且占用大量资源，这可能不是理想或预期的情况。在引用 Lambda 表达式作用域之外定义的变量之前，应仔细考虑是否绝对必要。

**问题：** 如果在 Lambda 表达式中引用一个打开的数据库连接（该连接通常会在定义表达式的方法结束时超出作用域），那么当方法完成时，数据库连接会发生什么情况？

## 第 3 课 处理事件

- 什么是事件？
- 定义事件
- 使用事件
- 使用事件的最佳实践
- 在图形应用程序中使用事件
- 演示：使用事件

事件使你能够指示应用程序中发生了重要情况，并且应用程序中的其他元素可能需要获悉此情况。例如，当用户在图形应用程序中单击按钮时，你通常希望运行一段执行与按钮单击相关操作的代码（例如将数据保存到文件）。本课介绍如何使用事件，并描述在应用程序中实现事件时应遵循的一些最佳实践。

### 目标

完成本课后，你将能够：

- 描述事件的目的。
- 定义事件。
- 引发和订阅事件。
- 解释与使用事件相关的一些最佳实践。
- 描述在图形应用程序中使用事件。

### 什么是事件？

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_125_0.png)

### 关键点

在 Visual C# 中，事件与委托非常相似。事实上，事件基于委托，尽管在语义上，事件的目的略有不同。

类型使用事件来指示重要情况并安排调用委托。虽然任何有权访问委托的对象都可以调用该委托，但只有定义事件的类型才能触发该事件。

当类型定义事件时，其他类型可以定义与事件关联的委托签名匹配的方法。然后，这些其他类型可以订阅该事件，并指定在引发事件时应运行此方法。

Microsoft .NET Framework 中的类广泛使用事件，包括几乎所有 Windows® Presentation Foundation (WPF) 控件。在必须开发需要通知使用类状态更改的类型的任何位置，都应使用事件。

**问题：** 公开暴露的委托实例与公开暴露的事件之间有什么区别？

### 定义事件

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_127_0.png)

### 关键点

事件基于委托，因此在定义事件之前，必须先定义委托。有一些约定指定了事件委托的标准签名；你应尽可能遵循这些约定。定义事件委托的标准约定是：委托不应返回值，并且应接受两个参数。第一个参数应为 object 类型，名为 sender。第二个参数应为 System 命名空间中 EventArgs 类的派生类，名为 e。如果事件在引发时不需要传递任何事件参数，可以直接使用 EventArgs 类。

下面的代码示例展示了用于事件的典型委托。

```csharp
public delegate void MyEventDelegate(object sender, EventArgs e);
```

定义事件时，使用 event 关键字并指定委托。通常将事件初始化为 null 值，因为这使类型能够在引发事件之前确定事件是否有订阅者（当方法订阅事件时，事件将不再为 null）。下面的代码示例展示了如何基于 MyEventDelegate 委托定义名为 MyEvent 的事件。

```csharp
public event MyEventDelegate MyEvent = null;
```

注意：委托是一种类型，可以位于命名空间或类级别；但是，事件是类成员，只能位于类级别。类级别的事件可以使用任何级别的委托，包括存在于其他程序集中的委托。如果要使用 .NET Framework 中定义的一些委托，这是常见做法。

定义事件时，通常应将事件设为 public，以便使用类可以看到该事件。定义事件时，请记住，委托的可见性必须至少与事件一样高——否则，使用类将无法创建委托的实例，因此也无法订阅你的事件。

注意：与委托不同，可以在接口中定义事件。

**问题：** 基于私有委托定义公共事件会产生什么结果？

### 补充阅读

有关事件的更多信息，请参阅事件 (C# 编程指南) 页面 http://go.microsoft.com/fwlink/?LinkId=192958。

