

在定义成员变量和方法时，通常良好的做法是限制对成员变量的访问（例如，私有类型），并定义无或限制较少的公共方法（例如，public）来提供对这些变量的访问。这些方法通常被称为 **获取器** 和 **设置器**（因为你可以从中获取或设置值）。

为了说明这个概念，让我们看看以下代码：

```
public class Bike
{
    private float speed;
    private int color;

    private void accelerate()
    {
        speed++;
    }

    public void setSpeed (float newSpeed)
    {
        speed = newSpeed;
    }

    public float getSpeed ()
    {
        return (speed);
    }

    private void turnRight()
    {
    }
}
```

在前面的代码中，我们声明了两个新方法：setSpeed 和 getSpeed。

- 对于 setSpeed：类型是 void，因为此方法不返回任何信息，且其访问权限设置为 public，因此可以无限制地访问。
- 对于 getSpeed：类型是 float，因为此方法返回速度，其类型为 float。其访问权限设置为 public，因此可以无限制地访问。

因此，我们可以在 Unity 中将至今创建的代码合并到一个程序（或新类）中，如下所示。

```
using UnityEngine;
using System.Collections;

public class TestCode : MonoBehaviour {
    public class Bike
    {
        private float speed;
        private int color;

        private void accelerate()
        {
            speed++;
        }

        public void setSpeed(float newSpeed)
        {
            speed = newSpeed;
        }

        public float getSpeed ()
        {
            return (speed);
        }

        private void turnRight()
        {
        }
    }

    public void Start ()
    {
        Bike myBike = new Bike();
        myBike.setSpeed (23.0f);
        print (myBike.getSpeed());
    }
}
```

在前面的代码中，与我们之前创建的代码相比，你可能会注意到至少两处差异：

- 在代码开头，添加了以下两行代码：

```
using UnityEngine;
using System.Collections;
```

- 关键字 using 称为指令；在这种情况下，它用于导入所谓的命名空间；简单来说，添加此指令实际上是导入（或提供对）一组类或数据类型的访问权限。每个这些命名空间或“库”都包含对你的程序有用的类。例如，命名空间 UnityEngine 将包含用于 Unity 开发的类，而 System.Collections 将包含用于不同对象集合的类和接口。默认情况下，每当你在 Unity 中创建新的 C# 脚本时，都会包含这两个命名空间（及相关指令）。

- 我们在另一个名为 **TestCode** 的类中声明了我们的类 **Bike**。在此例中，**TestCode** 是包含类。

```
public class TestCode : MonoBehaviour {

```

- 每当你创建新的 C# 脚本时，脚本的名称（例如 **TestCode**）将用于定义脚本中的主类；即，**TestCode**。

- **语法 : MonoBehaviour** 表示类 **TestCode** 派生自类 **MonoBehaviour**。这通常被称为继承。

## 构造函数

如前一节所示，当创建新对象时，它默认会包含所有成员变量和方法。要创建此对象，我们将使用类名，后跟 ()，如下一个示例所示。

```
Bike myBike = new Bike();
myBike.color = 2;
myBike.speed = 12.3f;
```

事实上，在初始化新对象时，可以更改其某些属性。例如，与我们在前面的代码中设置对象的速度和颜色不同，最好能在创建对象时自动设置这些属性并相应地传递参数。嗯，这可以通过所谓的 **构造函数** 来完成。构造函数字面上帮助根据参数（也称为实参）和指令构建新对象。所以，例如，假设我们希望在创建自行车时指定其颜色；我们可以按如下方式修改 **Bike** 类，添加以下方法：

```
public Bike (int newColor)
{
    color = newColor;
}
```

这是一个新构造函数（方法名与类名相同），它接受一个整数作为参数；因此，在修改了我们类的描述（如上述代码所示）后，我们可以按如下方式创建新自行车对象：

```
Bike myBike = new Bike(2);
//myBike.color = 2;
myBike.speed = 12.3f;
```

我们甚至可以指定第二个构造函数，它将同时包含颜色和速度，如下所示：

```
public Bike (int newColor, float newSpeed)
{
    color = newColor;
    speed = newSpeed;
}
```

你可以在类中拥有不同的构造函数；初始化阶段使用的构造函数将是与传递的参数匹配的那个。

- 例如，假设我们为 **Bike** 类有两个构造函数。

```
public Bike (int newColor, float newSpeed)
{
    color = newColor;
    speed = newSpeed;
}
public Bike (int newColor)
{
    color = newColor;
}
```

如果按如下方式创建新 **Bike** 对象：

```
Bike newBike = new Bike (2)
```

...则将调用第一个构造函数。

如果按如下方式创建新 **Bike** 对象：

```
Bike newBike = new Bike (2, 10.0f)
```

...则将调用第二个构造函数。

你可能还会想，如果使用以下代码会发生什么，因为未定义默认构造函数。

```
Bike newBike = new Bike ();
```

事实上，每当你创建类时，默认构造函数也会被（隐式地）定义，并且每当使用 **new** 运算符且不带参数创建新对象时都会调用它。这称为默认构造函数。在此情况下，将使用每种数值成员变量类型的默认值（例如，整数为 0，布尔变量为 false）。

> 请注意，构造函数的访问权限通常是 public，除非在特殊情况下我们希望类不被实例化（例如，仅包含 **静态** 成员的类）。另请注意，与变量一样，如果未指定访问修饰符，则默认为 **私有**。方法也是类似。

## 析构函数

与构造函数一样，当对象被删除时，将调用相应的析构函数。其名称与类相同，并前面加上波浪号 ~，如下一个代码片段所示。

```
~Bike()
{
    print("Object has been destroyed");
}
```

也就是说，析构函数既不能接受参数（或实参），也不能返回值。

## 类的静态成员

当方法或变量声明为静态时，类中仅存在此成员的一个实例。因此，静态变量将在此类的实例之间“共享”。静态变量通常用于在不实例化类的情况下检索常量。静态方法也是如此：它们可以在不实例化类的情况下被调用。如果你想创建和使用工具，这将非常有用。例如，在 Unity 中，可以使用方法 `GameObject.Find()`；此方法通常可以根据对象名称查找特定对象。让我们看看以下示例。

```
public void Start()
{
    GameObject t = (GameObject) GameObject.Find("test*");
}
```

在前面的代码中，我们查找名为 test 的对象，并将结果存储在类型为 `GameObject` 的变量 `t` 中。但是，当我们使用语法 `GameObject.Find` 时，我们使用的是来自类 `GameObject` 的静态方法 `Find`。在 Unity 中，还有许多其他静态函数可供使用，包括 `Instantiate`。同样，许多函数可以在不需要实例化对象的情况下被调用。以下代码片段基于类 `Bike` 提供了另一个示例。

