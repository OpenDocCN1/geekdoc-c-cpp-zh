
请在类的开头添加以下代码：

```
string lastName = "Blog";
```

请按如下方式修改名为 sayHello 的函数：

```
void sayHello(string name)
{
//print ("Hello " + name);
print ("Hello " + name + ""+lastName);
}
```

在前面的代码中，变量 lastName 被添加到新消息的末尾。

如果保存代码并运行场景，您应该在控制台窗口中看到消息出现。

请注意，在这种情况下，由于该变量在任何方法之外声明，因此可在整个类中访问，它被称为成员变量。

## 创建您的第一个类

在上一节中，我们创建了变量和方法。因此，在这个阶段，您应该对这两个概念都很熟悉。

我们现在将开始探讨一些简单的面向对象原则并创建自己的类。这里的想法是创建一个名为 Cube 的类，它将包含我们迄今所见的大部分面向对象概念，例如成员变量、方法、构造函数和析构函数。我们还将考虑并应用变量的访问级别，并将使用数组和循环等其他有用结构来使我们的代码更高效。

那么让我们开始吧：

首先，从 Unity 的 Project 视图中，创建一个新的 C# 脚本并将其重命名为 Cube（即，Create | C#

此类将用作模板来创建类型的对象

打开此脚本。

替换这一行

```
public class Cube : MonoBehaviour
```

替换为这一行

```
public class Cube
```

这是因为我们的新类不会扩展 MonoBehaviour 类。

在类的开头添加以下代码行（新代码为粗体）。

```
public class Cube
{
private float speed;
private int color;
protected string name;
private float xPos, yPos, zPos;
}
```

在前面的代码中：

我们声明了几个成员变量：name 以及三个将用于立方体坐标的 float 变量。

接下来，我们将为这个类创建一个构造函数。如前面所见，当实例化 Cube 类的对象时（例如，创建新立方体时），将使用构造函数。

请在类中添加以下代码

```
public Cube()
{
speed = 1.0f;
color = 2;
name = "Cube";
xPos = yPos = zPos = 0.0f;
Debug.Log("I am a new cube and my name is" + name);
}
```

在前面的代码中：

我们设置了成员变量的值，还设置了将定义立方体位置的三个 float 变量的值。最后，我们在控制台窗口中写入新 Cube 对象的名称。

到这个阶段，我们已经定义了类。我们还定义了成员变量和方法，以及这个类的构造函数。后者将使从其他脚本创建新立方体成为可能。所以现在，我们可以按照以下方式从名为 Game 的脚本开始创建新立方体：

请保存名为 Cube 的类中的代码。打开名为 Game 的脚本。在这个阶段，这个脚本（该脚本应该已经链接到名为 GameObject 的空对象）。为了清晰起见，如果您愿意，可以注释 Start 或 Update 函数中已存在的任何代码。将以下代码添加到 Start 函数中。

```
Debug.Log ("Creating a new cube");
Cube cube = new Cube ();
```

在前面的代码中：

我们在控制台窗口中写入消息 "Creating a new cube"。我们还通过调用其构造函数来创建一个新立方体。您可能会注意到语法：

```
className nameOfVariable = new className ();
```

现在您可以保存代码并运行场景，您应该在控制台窗口中看到消息 "Creating a new cube" 和 "I am a new cube and my name is Cube"。

第二条消息的原因是，通过编写以下语句 ...

```
Cube cube = new Cube ();
```

... 我们实际上从类中调用默认构造函数，并且知道，其中之一，此构造函数将设置并显示新立方体的名称。

## 重载我们的构造函数

现在我们已经创建并实例化了一个简单的类，我们将探讨重载的概念。如您可能记得，重载方法意味着定义多个同名但参数类型不同的方法；在我们的例子中，我们将重载构造函数，以便在实例化时（即，基于我们的 Cube 类创建新对象时），我们可以选择调用不同的构造函数，每个构造函数使用不同的参数来创建新对象。

重载是更广泛的多态性概念的一部分，在我们的例子中，一个方法可以采用多种（即，“poly”）形状（即，“morph”）。

请将以下代码添加到名为 Cube 的类中（即，在最后一个右花括号之前）。

```
public Cube(int newColor)
{
    speed = 1.0f;
    color = newColor;

    name = "Cube";
    xPos = yPos = zPos = 0.0f;
    Debug.Log("I am a new cube and my name is" + name);
    Debug.Log("My Color Number is " + color);
}
```

在前面的代码中：

我们定义了一个名为 Cube 的新方法，它接受一个整数参数，在该方法中将被称为 newColor。成员变量 color 将设置为名为 newColor 的参数的值。与其他 Cube 构造函数一样，成员变量 xPos、yPos 和 zPos 将被设置。

我们现在需要做的最后一件事是修改名为 Game 的脚本中对构造函数的调用，以便我们实例化一个新 Cube，但使用我们刚刚定义的构造函数。

请打开名为 Game 的脚本。按如下方式修改它：

```
//Cube cube = new Cube ();
Cube cube2 = new Cube (2);
```

在前面的代码中：

我们创建一个名为 cube2 的新立方体。我们调用一个构造函数并传递值 2。因为调用了构造函数并且传递了一个 int 参数，因此将相应地调用第二个构造函数（它接受一个整数参数）。

结果，第二个构造函数被调用，值 2 应该用于定义新立方体的颜色编号。

完成此操作后，您可以保存两个脚本并运行场景。您应该在控制台窗口中看到一条消息说 “I am a new cube and my name is Cube”，后跟 “My Color Number is 2”。

## 使用常量变量

在本节中，我们将使用常量变量；如果您记得，常量变量具有恒定值；在我们的例子中，这将用于将颜色编号与颜色名称关联，以便更容易记住和使用；因此我们将执行以下操作：

- 定义将对应于每个新立方体所用颜色的常量变量。
- 将每个变量与一个名称关联。
- 在创建立方体时使用常量变量来定义其颜色。
- 在控制台窗口中显示立方体的颜色。

那么让我们开始吧：

请在类的开头添加以下代码

```
public const int COLOR_BLUE = 0, COLOR_RED=1,
COLOR_YELLOW = 2, COLOR_GREEN = 3;
```

在前面的代码中：

我们定义了四个名为 COLOR_BLUE、COLOR_RED、COLOR_YELLOW 和 COLOR_GREEN 的常量变量。每种颜色分别关联到数字 0、1、2 和 3。这些变量是 public 的，这意味着它们可以从任何位置访问。

接下来，我们将创建一个显示立方体颜色的函数；在此过程中，我们还将使用条件语句。

请将以下方法添加到类中

```
public void displayColor()
{
    if (color == COLOR_BLUE)
    Debug.Log ("My Color is blue");
    else Debug.Log ("My color is not blue");
}
```

在前面的代码中：

我们定义了一个名为 displayColor 的新方法。我们检查立方体的颜色是否为蓝色（即其值为 COLOR_BLUE）。如果是这种情况，我们将打印消息 "My Color is blue"。否则，我们将打印消息 "color is not blue"。

在这个阶段，我们只需要修改名为 Game 的脚本，以便我们可以基于常量变量（用于立方体的颜色）创建一个新立方体，并且也显示此颜色。

请打开名为 Game 的脚本。

将以下代码添加到 Start 函数中。

```
Cube cube3 = new Cube (Cube.COLOR_BLUE);
cube3.displayColor ();
```

在前面的代码中：

我们创建一个名为 cube3 的新 Cube 变量。我们调用第二个构造函数，传递一个整数变量；但是这次，我们使用常量变量（因为它更容易记住）来定义其颜色。
