

bool NumbersAreTheSame(int a, int b)
{
    bool returnValue;
    if (a == b)
    {
        returnValue = true;
    }
    else
    {
        returnValue = false;
    }
    return returnValue;
}

在这种情况下，如果 a 和 b 是相同的数字，则函数返回 true。如果两个数字不同，则函数返回 false。这工作良好，但如果我们使用多个 return，也可以将代码缩短几行。

bool NumbersAreTheSameSimple(int a, int b)
{
    if (a == b)
    {
        return true;
    }
    else
    {
        return false;
    }
}

return 关键字可以出现在多个位置。然而，这可能会导致一些问题。如果我们仅基于有限的情况返回一个值，编译器会捕获此问题。

bool ~~NumbersAreTheSameSimple~~(int a, int b)
{
    if (a == b)
    {
        return true;
    }
    // else
    // {
    //     return false;
    // }
}

此示例将导致以下错误：

```
Assets/Example.cs(16,6): error CS0161: `Example.NumbersAreTheSame(int, int)': not all code paths return a value
```

上述内容最简单的形式是在单行上返回。

bool NumbersAreTheSameMostSimple(int a, int b)
{
    return a == b;
}

其余的可能性都需要有一个返回值。就 Unity 3D 所期望的而言，代码的所有路径都需要返回一个有效的 bool。返回值始终需要被满足，否则代码将无法编译。

### 6.2.3.3 使用参数

反复进行这些小更改变得麻烦，因此他们将一些事情留给其他人更改，直到他们喜欢结果为止。Input 类中的每个函数都返回一个唯一值。我们可以通过查看 `Input.GetKey()` 的结果来观察这些。

输入 Input 后，将显示带有 Input 类成员的弹出窗口。其中包括 GetKey。输入 GetKey 并添加第一个括号后，将显示带有各种输入列表的另一个弹出窗口。选择 KeyCode.A。还有许多其他输入选项可用，请随意尝试它们。

要测试此代码，请运行游戏并观察 Console 面板中的输出。按住键盘上的 "a" 键，并在按下按键时观察 false 输出被替换为 true。使用 `print()` 函数一次测试一件事是检查各种函数功能的简单方法。测试 `Input.GetKey()` 函数中找到的各种其他按键。

```
Vector3 Movement(float dist)
{
    Vector3 vector = Vector3.zero;
    if (Input.GetKey(KeyCode.A))
    {
        vector.x -= dist;
    }
    if (Input.GetKey(KeyCode.D))
    {
        vector.x += dist;
    }
    if (Input.GetKey(KeyCode.W))
    {
        vector.z += dist;
    }
    if (Input.GetKey(KeyCode.S))
    {
        vector.z -= dist;
    }
    return vector;
}
```

我们应该向 Movement() 函数添加一个参数。通过这种方式，我们可以以简单的方式更改 Movement() 函数内部的变量，并保持函数的可移植性。用参数名称替换 0.1f 值。这意味着放入函数参数列表中的任何内容都将复制到使用它的每个语句中。

这意味着我们需要向 Movement() 函数的参数列表传入一个参数。我们可以通过输入一个简单的 float 来测试，这是 Movement() 参数列表所期望的。

```
transform.position += Movement(0.2f);
```

这意味着我们只是减少输入数字的次数。我们希望使这个数字更易于编辑，并且可以在编辑器中修改。

```
public float Speed;
```

添加一个 public float，以便 Inspector 面板可以看到它。然后将变量添加到 Movement() 的参数列表中。

![](img/c2d973d966e3bd0374c67db0671bafd0_309_0.png)

在 Inspector 面板中更改 Delta 的值并运行游戏。现在，WASD 键将以不同的速度移动立方体，这要归功于使用公共变量。有几种不同的方法可以做到同样的事情。例如，我们可以忽略使用参数，并用 Delta 代替 Dist。然而，这意味着函数将依赖于函数外部的一行代码才能工作。在您想要使用函数的每个地方，都必须在类级别编写 public float Delta 语句。

## 6.2.4 赋值运算符

用于向变量填充数据的运算符称为赋值运算符。在之前的章节中，我们一直使用 = 为变量赋值。有不同类型的赋值运算符具有附加功能。

```
void UpdateAssignmentOperators()
{
    transform.position += new Vector3(0.1f, 0, 0);
}
```

向 Vector3 介绍 += 运算符。当成对使用运算符时，它们之间没有空格。+ 运算符将两个值相加。= 运算符将值赋给变量。如果 + 和 = 之间有空格，将引发语法错误。+= 运算符允许您将两个向量相加，而无需再次使用原始变量名。这也适用于单个数字。An int MyInt += 1; 同样有效。与其使用 position.z = position.z + 0.1f，不如使用 position.z += 0.1f，这样输入更少。如果您运行上面的代码，您将看到立方体向正 x 方向滑动。

### 6.2.4.1 基本示例

该示例使用在 ClassMembers 脚本的 Update() 函数中调用的函数。正如我们在 ++ 和 -- 一元运算符中所见，+= 运算符及其负向版本 -= 的工作方式类似。一个重要且容易忘记的区别是，++ 和 -- 仅适用于整数数据类型。+= 和 -= 适用于整数和浮点数据类型。

```
float f = 0;
void UpdateAssignmentOperators()
{
    f += 0.25f;
    Debug.Log(f);
}
```

在此示例中，f 变量将在每次调用 update 时增加 0.25f。在上面的代码片段中，这种增加是整数无法完成的。这就像说 f = f + 0.25f；虽然 += 看起来更整洁，或者程序员可能会说“更简洁”。更改主要是出于美观考虑，程序员是一群挑剔的人，因此 += 是增量值的首选方法。

学习编程的一部分是解读晦涩运算符背后的含义，这只是一个例子。我们肯定会遇到更多神秘的运算符，但如果您慢慢学习并练习使用它们，您会很快掌握它们。

```
transform.position += Movement(Speed);
```

与其使用新的 Vector3 来添加到 transform.position，不如使用一个函数。要使其工作，函数必须具有 Vector3 返回类型。为了使函数返回该类型，我们需要在函数中包含 return 关键字。

```
void UpdateAssignmentOperators()
{
    transform.position += Offset();
}
```

```
Vector3 Offset()
{
    return new Vector3(0.1f, 0.2f, 0.3f);
}
```

此函数现在是一个 Vector3 值。基于任何外部更改，返回的值也可以更改。这使我们的函数非常灵活且更加实用。同样，如果您运行此代码，立方体将向 x 轴滑动。此示例和之前的示例正在做完全相同的事情。不要忘记 C# 区分大小写，因此请确保整个函数中向量的名称相同。

```
Vector3 vector = Vector3.zero;
if (Input.GetKey(KeyCode.A))
{
    vector.x -= dist;
}
if (Input.GetKey(KeyCode.D))
{
    vector.x += dist;
}
if (Input.GetKey(KeyCode.W))
{
    vector.z += dist;
}
if (Input.GetKey(KeyCode.S))
{
    vector.z -= dist;
}
return vector;
```

如果 += 用于向值添加数字，则 -= 从数字中减去一个值。还有更多此类变体，但它们将不得不等到第 8.9 节。

Movement() 函数是可移植的。如果您将函数复制到另一个类，您就创建了可重用代码。正如任何程序员都会告诉您的，您应该始终编写可重用代码。该函数大部分独立运行。它依赖于函数外部的很少几行代码。它不依赖任何类作用域变量，因此您只需复制函数中现有的代码行。

此函数并非完全没有外部依赖。Input.GetKey 函数确实依赖于 UnityEngine 库，但有方法可以进一步减少这种依赖。要找出其他降低复杂性和依赖性的方法，我们需要学习更多技巧。

无论您何时需要读取输入并返回一个 Vector3 来移动某物，都可以使用此函数。将函数复制并粘贴到任何类中，然后将 transform.position += Movement(); 添加到该对象的 Update() 函数中，按下 WASD 键时它就会移动。

## 6.2.5 我们学到了什么

之前的讨论是对参数和返回值的介绍。我们开始学习如何使用类成员以及如何查找它们。还有很多东西要学，但我认为我们有了一个相当不错的开端，并有足够的基础通过在游戏引擎中摸索来构建。

是时候开始让函数与其他函数通信了，为此，我们将开始编写一些可以相互通信的更多类。访问其他类将需要一些更有趣的技巧，随着我们学到的一切，我们扩展了可以用来构建工具的范围。

## 6.3 构建游戏—第 4 部分

玩家在游戏中看到的内容是游戏玩法的重要部分。摄像机控制与玩家控制同样重要。我们为玩家创建了一个简单的输入系统来移动和射击。接下来应该添加一些基本的摄像机行为。

### 6.3.1 ChaseCamera

如果目标是让摄像机简单地跟随玩家，我们可以使用一个简单的脚本，该脚本使用玩家的 x 和 z 坐标并将其添加到摄像机。我们需要查看一些技巧，以获得符合预期的效果。首先，我们将从一个类似于第 5 章中 Mover 脚本的脚本开始。

```
```csharp
public class ChaseCamera : MonoBehaviour
{
    private GameObject _Target;
    private GameObject Target...

    private void Update()
    {
        if (Target == null)
            return;
    }
}
```
```

