

```
private Queue<IEnumerator> Movements;

public void AddMove(Moves move)
{
    if (Movements == null)
        Movements = new Queue<IEnumerator>();

    switch (move)
    {
        case Moves.None:
            Movements.Enqueue(MoveTo(Vector3.zero));
            break;
        case Moves.Left:
            Movements.Enqueue(MoveTo(Vector3.left));
            break;
        case Moves.Right:
            Movements.Enqueue(MoveTo(Vector3.right));
            break;
        case Moves.Forward:
            Movements.Enqueue(MoveTo(Vector3.forward));
            break;
        case Moves.Backward:
            Movements.Enqueue(MoveTo(Vector3.back));
            break;
    }
}
```

协程也已从 Pop() 改为 Dequeue()，以便从 Movements 队列中执行 IEnumerator 协程。

```
public void Move()
{
    if (Movements.Count > 0)
    {
        StartCoroutine(Movements.Dequeue());
    }
}
```

Movements.Count 在 Queue 和 Stack 上的工作方式相同。MoveQueue 的使用方式与 MoveStack 相同，只是使用 Queue 而不是 Stack 可能能更好地了解它将如何移动。

```
GameObject capsule = GameObject.CreatePrimitive(PrimitiveType.Capsule);
MoveQueue mover = capsule.AddComponent<MoveQueue>();
mover.AddMove(Moves.None);
mover.AddMove(Moves.Forward);
mover.AddMove(Moves.Left);
mover.AddMove(Moves.Right);
mover.AddMove(Moves.Right);
mover.AddMove(Moves.Backward);
mover.Move();
```

### 7.19.6. 我们学到了什么

组织和引用数据是编程的重要组成部分。因此，编程的大部分工作是收集、组织和重组数据；已经有许多机制可供在你自己的代码中使用。

学习 C# 中的每个系统并不是我们的目标。重要的是要记住，有一个系统可能对许多不同的情况都有用。当你开始记住它们时，以后可以查阅它们的用法。

学习任何语言最重要的一点是，存在 queue、stack 和 dictionary 等词汇，它们都以不同的方式管理数据。当你遇到看起来像是一系列需要处理的事物时，你应该查阅哪种系统最适合你当时的需求。

一次不可能学完所有内容。即使是任何编程语言的一半功能，也很难记住。不难的是在互联网上查找事物，并通过阅读一些示例来记住它们的用法。

最好的做法是观察这些结构在此处的使用方式。当你独自工作并遇到看起来熟悉的东西时，最好四处查找，并尝试回忆在这里学到的内容作为复习。然后将发现应用到当前任务中。

## 7.20 Lambda 表达式

现在我们正在遍历数组，是时候让这些数组为你工作了。Lambda 表达式对 C# 来说相对较新。该概念起源于 lambda 演算，这是 20 世纪 30 年代的发明。演算形式使用箭头，表示法有点像下面这样：

(x) -> x . x

Unity 3D 现在已更新至最新版本的 C#。Lambda 表达式最初是在 C# 3.5 中引入的。Lambda 表达式是对所谓匿名函数的升级。匿名函数基本上是可以作为变量存储的代码片段。这听起来有点像委托，在某些方面确实如此。

为了澄清，我们在前几章中已经对委托进行了一些基本用法。当我们创建委托时，需要提前做一些设置才能使用它们。只有在创建委托并定义用于保存委托任务的变量后，才能使用委托。Lambda 表达式允许在一行中创建和使用委托。

主要区别在于，匿名函数可以出现在 Start() 或 Update() 函数的中间。然后在使用前将其设置为变量。匿名函数声明后，其参数在使用它的同一语句中被赋值。因为匿名表达式在 C# 中仍然有效，因此了解它们的工作原理以及为什么 lambdas 取代了它们是件好事。

需要看到的一种奇怪的语法情况是，你可以在函数内部声明函数。

```
void UseFunctionInAFunction()
{
    /* this function is hidden outside    */
    /* of this function.                  */
    void FunctionInAFunction()
    {
        Debug.Log("I'm a function in a function.");
    };
    FunctionInAFunction();
    // I'm a function in a function.
}
```

这种做法的直接效用可能不明显，但说到保持代码可移植性时，这可能会派上用场。在能够保护和隐藏函数内部工作原理的复杂情况下，使用复杂函数作为抽象类继承的基础可能会受益。

这些奇怪情况出现的地方是委托和事件可能需要特殊情况的地方。

### 7.20.1 匿名表达式

匿名表达式基本上是可以出现在函数中间的短函数。这似乎有点奇怪，但一旦我们看到代码的样子，就会更有意义。

```
delegate void SomeDelegate();
void NamedExpression()
{
    Debug.Log("Named Expression called.");
}
void UseAnonymousExpression()
{
    // unnamed function assigned to SomeDelegate();
    SomeDelegate del = () => Debug.Log("Anonymous Expression called.");
    del += NamedExpression;
    del.Invoke();
    // Anonymous Expression called.
    // Named Expression called.
}
```

在大多数情况下，你会声明一个委托作为遵循的模板。在此示例中，一个名为 SomeDelegate() 的非常简单的委托返回 void 且没有参数。由于委托可以接受多个分配给它们的函数，上述代码显示 del 被分配了一个通过 () => Debug.Log(); 语法分配的 Debug.Log() 调用。随后是我们之前见过的更常见的 += NamedExpression; 语法。当在委托上调用 Invoke() 函数时，匿名分配和命名函数都会按分配顺序被调用。

```
delegate int Multiply(int a, int b);
void UseAnotherAnonymousExpression()
{
    Multiply m = (a, b) => a * b;
    Debug.Log("m = " + m.Invoke(5, 6));
    // m = 30
}
```

根据委托定义的复杂程度，匿名表达式的形式会有所不同。上述委托返回 int 值并接受两个参数。在函数体中，我们将 m 赋值为 (a, b) => a * b；debug 会打印出数学运算的结果。当然，这并不意味着在进行赋值时必须遵循任何规则。

```
m = (a, b) => a / b;
Debug.Log("m = " + m.Invoke(50, 5));
// m = 10
```

委托的名称是 Multiply，但我们可以“弄虚作假”，并按我们想要的方式分配委托的任何用途。这允许相当大的灵活性，尽管我们应该牢记名为 Multiply 的委托应当做它所说的事。

```
/*
 *
 *      +----------------+
 *      | input parameters |
 *      +----------------+
 *           |
 *           |
SomeDelegate del = () => {};
 *
 *           |
 *           |
 *      +----------------+
 *      | lambda expression |
 *      +----------------+
 *
 */
```

```
/*
 *
 *      +----------------+
 *      | input parameters |
 *      +----------------+
 *           |
 *           |
Multiply mult = (a, b) => a + b;
 *
 *           |
 *           |
 *      +----------------+
 *      | lambda expression |
 *      +----------------+
 *
 */
```

语法涉及两个主要部分：一组用 () 指示的输入参数，后跟 => 运算符和一个表达式。表达式可以用一组花括号封装，或者如果足够简单，表达式可以与 => 运算符出现在同一行中。Lambda 表达式旨在是简短快速的语句，因此在大多数情况下，通常使用单行且不带花括号。

这些被称为匿名表达式，因为赋值的表达式部分没有名称。当将委托分配给函数时，我们使用指向函数的名称。例如 void SomeDelegatedTask() 可以分配给委托。使用匿名表达式时，没有分配命名函数，它只是没有围绕命名函数的代码。

#### 7.20.1.1 基本示例—Action Func 和 表达式

函数旨在被重复使用。在许多情况下，编写只使用一次的委托类型可能感觉有点冗长。同样，编写用于分配给只调用一次的委托的函数也可能感觉写得过多。为了避免编写不必要的代码，lambda 函数可以减少完成复杂行为所需的多余代码量。

```
void UseAction()
{
    IEnumerator delayedCall(Action del)
    {
        Debug.Log("Delayed Call Started.");
        yield return new WaitForSeconds(3f);
        Debug.Log("Delayed Call Finished.");
        del.DynamicInvoke();
    }

    StartCoroutine(delayedCall(() => Debug.Log("A Basic Action.")));
    // Delayed Call Started.
    // (3 seconds)
    // Delayed Call Finished.
    // A Basic Action.
}
```

