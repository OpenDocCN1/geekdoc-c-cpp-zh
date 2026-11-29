

```csharp
using UnityEngine;
using System.Collections;
public class MyFirstScript : MonoBehaviour
{
    // Use this for initialization
    private int number;
    private string myName;
    private int counter;

    void Start ()
    {
        number = 1;
        myName = "Patrick";
        //print("Hello " + myName + "Your number is " +number);

        int localVariable = 3;
        //print("local variable: "+localVariable);
        counter = 0;
        myFirstMethod();
    }

    // Update is called once per frame
    void Update ()
    {
        counter = counter + 1;
        //print ("counter="+counter);
    }

    public void myFirstMethod()
    {
        print ("Hello World");
    }
}
```

你可能会好奇，为什么方法 Update 和 Start 没有包含任何访问修饰符（例如 public 或 private）。这是因为在 C# 中，成员方法的默认访问修饰符是 private。因此，如果未为方法指定访问修饰符，它将被视为私有方法。

请注意，方法在脚本中的位置（即在末尾或开头）无关紧要，只要它在类（MyFirstScript）内部且在任何其他方法之外声明即可；因此，你需要在任何其他方法之外声明你的方法（即在某个方法的右花括号之后、在方法之前）；我们也可以轻松地将此方法写在脚本的开头或中间，而不会出现错误。

- 检查你的代码是否编写正确（即无错误）。
- 保存你的代码（CTRL + S）。
- 切换到 Unity（ALT + TAB）。
- 检查 Console 窗口中是否没有错误。
- 运行场景并检查消息是否显示“Hello World”。

## 定义带参数的方法

到目前为止，我们学习了不接受或返回任何参数的方法。目前，我们将创建一个仍然不返回任何数据，但接受一个或多个参数以执行计算的方法。

为了借用之前的例子，你给某人打电话，提供一些信息，并要求他们根据你的指示执行一个操作。为了说明这个概念，让我们创建一个新方法，该方法将根据作为参数传递的参数显示一条消息。

- 请在类的末尾（即最后一个右花括号之前）键入以下代码。

```csharp
public void mySecondMethod(string name)
{
    print ("Hello, your name is " +name);
}
```

- 在前面的代码中，我们创建了一个名为 mySecondMethod 的方法。它接受一个名为 name 且类型为 String（即文本）的参数。因此，当我们调用此方法并在括号中包含一个字符串变量时，该变量在该方法中将被引用为 name。

- 让我通过以下代码来说明。

```csharp
mySecondMethod("Patrick");
```

如果我们将前面的代码键入到 Start 方法中，方法 mySecondMethod 将把变量 name 设置为字符串 Patrick，然后显示消息 Hello Patrick。变量 name 是方法 mySecondMethod 的局部变量。

如果你还没有这样做，请将以下代码添加到 Start 方法中。你可以将单词 Patrick 替换为你自己的名字。

```csharp
mySecondMethod("Patrick");
```

- 保存你的代码，切换到 Unity，检查 Console 窗口中是否有任何错误，然后运行场景。
- 你应该会看到，在其他消息中，显示消息“Hello, your name is Patrick”。
- 你现在可以更改对该方法的调用，并将你自己的名字作为参数传递，然后在运行场景时查看结果。

请注意，我们本可以创建一个接受许多其他参数的方法。例如，我们本可以创建一个接受名和姓作为参数的方法，如下所示。

```csharp
public void myThirdMethod(string fName, string lName)
{
    print ("Hello, your name is " +fName+ " "+lName);
}
```

## 定义带参数并返回信息的方法

到目前为止，我们知道如何声明接受参数的方法；然而，我们尚未看到如何定义一个也返回信息的方法。

这种类型的方法，除了可能接受参数并处理这些信息之外，还会将信息返回到调用它的位置。

在以下示例中，我们将创建一个同时具备这三个功能的方法：它将被调用；然后接受出生年份作为参数，并计算并返回相应的年龄（基于当前年份）。

- 请在脚本末尾添加以下代码。

```csharp
public int calculateAge(int YOB)
{
    int age;
    age = 2016 - YOB;
    return (age);
}
```

在前面的代码中：

- 名为 calculateAge 的方法使用关键字 public 和 int 进行声明，因为其访问类型是 public，并且它将返回一个整数。
- 名为 calculateAge 的方法接受一个名为 YOB（Year Of Birth 的缩写）的参数。
- 方法 calculateAge 然后从当前年份中减去 YOB 并返回结果。

请将以下代码添加到 Start 方法中。

```csharp
int myAge = calculateAge(1998);
print("Your age is " + myAge);
```

在前面的代码中：

- 方法 calculateAge 被调用一次；它返回计算出的年龄，并且这个（返回的）值被保存在名为 myAge 的变量中。
- 然后将此变量 myAge 在 Console 窗口中打印。
- 保存你的代码，然后切换回 Unity。
- 检查 Console 窗口中是否没有错误，然后运行场景。
- 控制台应显示，在其他消息中，消息“Your age is 18”。

如你所见，根据你的需求，可以创建不同类型的方法。它们可能接受参数，也可能不接受；它们可能返回值，也可能不返回。

## 创建你自己的类

为了完成本节，了解如何创建和使用你自己的类将非常棒。因此，我们将简单地创建一个自行车类并使用它。那么，让我们开始吧。

- 请创建一个名为 Bike 的新 C# 脚本（即，从 Project 窗口中选择 Create | C# Script）。

```csharp
using UnityEngine;
using System.Collections;

public class Bike : MonoBehaviour {
    // Use this for initialization
    void Start () {
    }

    // Update is called once per frame
    void Update () {
    }
}
```

完成后，让我们编辑此脚本为我们的自行车添加一些功能。

- 我们可以先删除文本 :MonoBehaviour。这是因为我们的类将作为独立类使用，而不会继承 MonoBehaviour 类（该类主要用于场景中的游戏对象）。

- 然后我们可以删除方法 Start 和 Update，原因与上面解释的相同，因为我们将为我们的类 Bike 创建自己的方法。

- 因此，你的代码应该如下所示：

```csharp
using UnityEngine;
using System.Collections;
public class Bike
{

}
```

此时，我们有了一个可以用于新类的空白画布。

- 请在类的开头添加以下代码（就在注释 "Use this for initialization" 之前）。新代码以粗体突出显示。

```csharp
using UnityEngine;
using System.Collections;
public class Bike
{

    private string name;
    private float speed;
    private int nbWheels;

}
```

- 在前面的代码中，我们声明了三个类型为 string、float 和 int 的私有成员变量。这些将用于标识所创建自行车的名称、速度和轮子数量。

我们现在需要为我们的类定义一个或多个构造函数，以定义每个新自行车的功能。请在类中添加以下代码：

```csharp
//First Constructor
public Bike()
{
    name = "Just another bike";
    speed = 0.0f;
}
//Second Constructor
public Bike(string newName)
{
    name = newName;
    speed = 0.0f;
    Debug.Log ("Just created a new bike with the name" + name);
}
```

> 我们之前使用的方法 print 仅可供继承自 MonoBehaviour 类的类访问；在我们的情况中，我们已移除此继承（我们的类不再继承自 MonoBehaviour 类），因此我们改用方法 Debug.Log，该方法可从我们在脚本开头导入的 UnityEngine 库中访问；这等同于方法 print。

- 第一个构造函数将在创建对象但实例化时未使用任何参数时使用。我们可以看到，默认情况下，我们只是将此自行车的名称设置为“Just another bike”，速度设置为 0。如果我们使用以下代码创建新自行车，将调用此构造函数。

```csharp
Bike bike1 = new Bike();
```

- 下一个构造函数接受一个字符串作为参数；这意味着，如果我们创建一个新自行车并在从该类创建对象（即实例化）时传递一个字符串作为参数，将调用它。我们可以看到，如果是这种情况，自行车的名称将被设置为（或初始化为）传递给此构造函数的参数，其速度将被设置为 0。如果我们使用以下代码创建新自行车，将调用此构造函数。

```csharp
Bike bike2 = new Bike("Name of the Bike");
```

到现在为止，你的代码应该如下所示（如果不是，你可以使用下面的代码作为模板）。

