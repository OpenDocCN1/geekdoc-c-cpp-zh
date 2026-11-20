

我们使用常量变量 Cube.COLOR_BLUE 来定义此立方体的颜色。之所以可行，是因为该变量虽然属于类，但是 public 的，这意味着我们可以从任何位置访问它。我们将常量变量 Cube.COLOR_BLUE 用作参数；你可能注意到，变量 Cube.COLOR_BLUE 可以在无需实例化新立方体的情况下使用。然后我们调用方法 displayColor（它是 public 的）来显示立方体的颜色。

现在你可以保存代码并运行场景，控制台窗口应显示消息“I am a new cube and my name is cube”，后跟“My Color Number is

### 常量和静态变量

在上一节中，我们已使用常量变量来定义所创建立方体的颜色。我们也本可以改用静态变量，因为这些变量有相似之处；然而，它们在多个方面也有所不同：

- 静态变量和常量变量在同一类的实例之间共享。
- 常量变量在声明后不能更改，而静态变量之后可以修改。
- 常量变量不能在函数中设置，而静态变量可以。

## 使用 switch case 结构

在本节中，我们将使用一些有趣的结构来使代码更高效。

如上一节所示，我们使用了函数 displayColor 来显示立方体的颜色；为此，我们使用了条件语句在控制台窗口中显示之前先测试颜色的值。

你可能注意到，如果我们想测试四种不同的颜色，将使用四个不同的条件语句，但这可能没有必要。相反，我们可以使用 switch case 结构；如果你记得，此结构允许根据整数的值跳转到代码的特定部分；因此，我们可以使用 switch 结构来显示取决于立方体颜色的消息。

那么，让我们开始吧：

请将以下代码添加到脚本中

```csharp
public void displayColor2()
{
    switch (color)
    {
        case COLOR_BLUE: {Debug.Log ("My Color is blue");break;}
        case COLOR_RED: {Debug.Log ("My Color is red");break;}
        case COLOR_YELLOW: {Debug.Log ("My Color is yellow");break;}
        case COLOR_GREEN: {Debug.Log ("My Color is green");break;}
        default: break;
    }
}
```

在上述代码中：

我们定义了一个名为 displayColor2 的公共方法。然后我们基于变量 color 创建一个 switch 结构；换句话说：我们将根据变量 color 的值切换到代码的特定分支。

在我们的情况中，如果变量 color 等于变量 COLOR_BLUE 的值，我们将写入消息“My Color is blue”。在这种情况下，所有指令都写在花括号内（虽然这不是强制性的），最后一条指令是 break。这意味着在控制台窗口中显示消息后，我们将退出 switch 结构；这确保了 switch 结构中的所有分支都是互斥的；换句话说，我们将使用分支 1 或分支 2，但不会一次经过多个分支。

我们以类似的方式处理红色、黄色和绿色。

switch 结构以以下代码结束：

```csharp
default:break;
```

这意味着如果没有分支被执行，将执行此 default 分支，然后我们将退出 switch 结构。

现在你可以保存代码。我们将在下一节中对其进行测试；但是，如果你想现在进行测试，可以按如下方式修改 Game 类：

```csharp
//cube3.displayColor();
cube3.displayColor();
```

## 使用数组和循环

为了能够测试在上一节中创建的 switch 结构，我们将开始创建四个不同的盒子，每个盒子都有不同的颜色。

请将以下代码添加到名为 Game 的脚本的 Start 函数中。

```csharp
Cube[] cubes = new Cube[4];
```

```csharp
for (int i = 0; i <= 3; i++)
{
    cubes[i] = new Cube(i);
    cubes[i].displayColor2();
}
```

在上述代码中：

我们创建一个立方体数组；该数组将包含四个立方体。

然后我们创建一个从 0 到 3 的循环，增量为 1（即：0、1、2 和 3）。

在此循环中，我们定义属于名为 cubes 的数组的每个 Cube。

对于这些 Cube 中的每一个，我们调用类的第二个构造函数，并传递名为 i 的变量的值（即 0、1、2 或 3）来定义立方体的颜色。

完成此操作后，我们为这些立方体中的每一个调用成员方法 displayColor2，以便显示相应的颜色。

完成此操作后，为了能够在控制台窗口中查看相应的消息，你可以注释 Game 脚本中的以下代码。

```csharp
//Cube cube = new Cube ();
//Cube cube2 = new Cube (2);
//cube.displayColor ();
//Cube cube3 = new Cube (Cube.COLOR_BLUE);
//cube3.displayColor ();
```

你也可以注释类中第一个构造函数的以下行

```csharp
//Debug.Log("My Color Number is " + color);
```

现在你可以保存代码并运行场景；你应该在控制台窗口中看到以下消息：“My Color is blue”、“My Color is red”、“My Color is yellow” 和 “My Color is green”。

现在这已经可以工作了，为了简化代码，我们还可以做最后一件事：不使用 switch 结构，而是使用一组定义每个立方体颜色的字符串变量数组。

让我们看看如何实现：

请在类开头添加以下代码

```csharp
private string [] colors = {"BLUE", "RED", "YELLOW",
"GREEN"};
```

在上述代码中，我们定义了一个名为 colors 的字符串值数组，并用相应的字符串值初始化了该数组。

请向名为 Cube 的类添加以下方法

```csharp
public void displayColor3()
{
    Debug.Log("My Color is "+colors[color]);
}
```

在上述代码中：

我们定义了一个名为 displayColor3 的公共方法。

在此方法中，我们显示当前立方体的颜色。

为此，我们使用成员变量 color 作为索引，在名为 colors 的数组中选择相应的字符串。例如，如果我们创建了一个蓝色立方体，其成员变量 color 应等于 0，因此相应的字符串将位于名为 colors 的数组的索引 0 处，该字符串对应于“BLUE”。

其他颜色也是如此；关键在于，在定义名为 colors 的数组时，确保检查数组中字符串的顺序（例如 BLUE 或 RED）是否与为常量变量 COLOR_BLUE（即 0）、COLOR_RED（即 1）等定义的颜色名称相对应，依此类推。

最后，你可以按如下方式修改脚本 Game（新代码为粗体），以便调用名为 displayColor3 的新函数，而不是 displayColor2。

```csharp
for (int i = 0; i <= 3; i++)
{
    cubes[i] = new Cube(i);
    //cubes[i].displayColor2 ();
    cubes[i].displayColor3 ();
}
```

做出这些更改后，你可以保存代码并运行场景；你应该在控制台窗口中看到以下消息：“My Color is blue”、“My Color is red”、“My Color is yellow” 和 “My Color is green”。

如你所见，有许多方法可以组合条件语句、循环和数组，以便优化你的代码。

## 在场景中实例化可视对象

迄今为止，我们创建的对象在场景视图中没有任何相应的可视对象。因此，在本节中，我们将在屏幕上实例化一个与脚本中创建的立方体相对应的新立方体。这将是将迄今所学概念与 Unity 对象和原始体相结合的一种有趣方式；我们还将使用继承的概念。

因此，我们将执行以下操作：

- 为 Cube 类创建一个新构造函数，用于处理立方体的名称、位置和颜色；这样新立方体可以在场景视图中轻松识别。
- 创建一个名为 VisualCube 的新类，该类继承自 Cube 类。修改此新类，使其除了继承自父类的成员方法和变量外，还能根据立方体的位置、颜色和名称在场景视图中创建立方体的可视表示。

那么，让我们开始吧：

请打开名为 Cube 的脚本。在类开头添加以下代码。

```csharp
protected Vector3 position;
```

在上述代码中：

我们声明了一个名为 position 的 Vector3 变量。该变量是 protected 的，这意味着它将可从 Cube 类及其子类访问。

完成此操作后，我们将按如下方式创建一个名为 VisualCube 的新类：

请创建一个名为 VisualCube 的新 C# 脚本。打开此脚本。按如下方式修改第一行：

