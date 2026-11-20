

如果这样创建一个新的 Bike 对象：
Bike newBike = new Bike (2)

...则将调用第一个构造函数。

如果这样创建一个新的 Bike 对象：
Bike newBike = new Bike (2, 10.0f)
...则将调用第二个构造函数。

你可能还会想，如果使用以下代码会发生什么，因为没有定义默认构造函数。
Bike newBike = new Bike ();

事实上，每当你创建类时，默认构造函数也会被（隐式）定义，并且在使用 new 运算符且不带参数创建新对象时被调用。这称为默认构造函数。在这种情况下，将使用每种数值成员变量类型的默认值（例如，整数为 0，布尔变量为 false）。

请注意，构造函数的访问权限通常是 public，除非在特殊情况下我们希望类不能被实例化（例如，仅包含静态成员的类）。还要注意，与变量一样，如果未指定访问修饰符，则默认为 private。方法也是如此。

## 析构函数

与构造函数一样，当对象被删除时，将调用相应的析构函数。其名称与类相同，并由波浪号前缀，如下一个代码片段所示。

```
~Bike()
{
//add some code here;
}
```

话虽如此，析构函数既不能接受参数（或参数），也不能返回值。

## 类的静态成员

当方法或变量声明为 static 时，一个类中只存在该成员的一个实例。因此，静态变量将在该类的实例之间“共享”。静态变量通常用于在不实例化类的情况下检索常量。静态方法也是如此：它们可以在不实例化类的情况下被调用。如果你想创建和使用工具，这会非常有用。例如，在 Unity 中，可以使用该方法。该方法通常可以根据对象名称查找特定对象。让我们看下面的示例。

```
public void Start()
{
GameObject t = (GameObject) GameObject.Find("test");
}
```

在前面的代码中，我们查找名为 test 的对象，并将结果存储在类型为 t 的变量中。但是，当我们使用语法时，我们使用类中可用的静态方法 Find。在 Unity 中，你可以使用许多其他静态函数，包括。同样，这些函数可以在不需要实例化对象的情况下调用。下面的代码片段基于类提供了另一个示例。

```
using UnityEngine;
using System.Collections;
public class TestCode : MonoBehaviour {
public class Bike
{
private float speed;
private int color;
private static int nbBikes;

public void countBikes()
{
nbBikes++;
}
public int getNbBikes()
{
return (nbBikes);
}
}

void Start ()
{
Bike bike1 = new Bike();
Bike bike2 = new Bike();
bike1.countBikes();
bike2.countBikes();
print("Nb Bikes:"+bike1.getNbBikes());
}}
```

下面的代码说明了静态函数的用法。

```
using UnityEngine;
using System.Collections;
public class TestCode : MonoBehaviour
{
public class Bike
{
private float speed;
private int color;
public static void sayHello()
{
print("Hello");
}
}
public void Start()
{
Bike.sayHello();
}
}
```

前面的代码将产生以下输出：

Hello

在前面的代码中，我们声明了一个名为的静态方法。然后在 start 方法中调用该方法，而无需实例化（或创建）一个新。这是因为，由于其 public 和 static 属性，它可以从程序中的任何位置访问。

## 继承

希望到目前为止一切都很清楚，因为我们将探讨面向对象编程中一个非常有趣且重要的原则：继承。继承的主要思想是对象可以从其他对象（其父对象）继承属性。在继承这些属性时，它们可以保持不变，也可以演变并覆盖一些继承的属性。这非常有趣，因为它可以通过为所有共享相似特征的对象创建具有通用属性的类来最小化代码，然后，如果需要，可以覆盖和自定义其中一些属性。

让我们以车辆为例；它们通常具有以下属性：

- 轮子数量。
- 速度。
- 乘客数量。
- 颜色。
- 加速能力。
- 停止能力。

因此，我们可以例如创建以下类：

```
class Vehicles
{
private int nbWheels;
protected float speed;
private int nbPassengers;
private int color;
public void accelerate()
{
speed++;
}
}
```

这些特性可以例如应用于汽车、自行车、摩托车或卡车。但是，所有这些车辆也有所不同；其中一些可能有发动机或方向盘，也可能没有。因此，我们可以创建一个基于但与电动化事实相关的特定性的子类，称为。这些附加属性可能是：

- 发动机尺寸。
- 汽油类型。
- 汽油液位。
- 加油能力。

下面的示例说明了如何创建此类。

```
class MotoredVehicles: Vehicles
{
private float engineSize;
private int petrolType;
private float petrolLevels;
public void fillUpTank()
{
petrolLevels+=10;
}
}
```

定义类时，其名称后面跟着。这意味着它继承自类。因此，它将默认使用类中已包含的所有方法和变量。我们为此类创建了一个新的成员方法，称为

在前面的示例中，你可能会注意到为类 Vehicles 定义的方法和变量没有出现在这里；这是因为它们被隐式添加到这个新类中，因为它继承自类

在 Unity 中，每当你创建一个新类时，它将默认继承自 MonoBehaviour 类；因此，它将隐式包含该类的所有成员方法和变量。其中一些方法包括 Start 或例如。

使用继承时，父类通常称为基类，而子类称为继承类

现在，虽然子类从父类继承“行为”，但这些行为始终可以被修改，或者简单地说，被覆盖。但是，在这种情况下，基方法（在父类中定义的方法）必须声明为 virtual。另外，在覆盖此方法时，必须使用关键字 override。这在以下代码中说明。

```
class Vehicles
{
private int nbWheels;
protected float speed;
private int nbPassengers;
private int color;
public virtual void accelerate()
{
speed++;
}
}
```

```
class MotoredVehicles : Vehicles

{
private float engineSize;
private int petrolType;
private float petrolLevels;
private void fillUpTank()
{
petrolLevels += 10;
}
public override void accelerate()
{
speed += 10;
}
}
```

在前面的示例中，虽然方法 accelerate 从类继承。它通常会将速度增加一。但是，通过覆盖它，我们确保在从类实例化的对象中，每次加速都会将速度增加 10。我们可以从子类 MotoredVehicles 访问成员变量 speed，因为它已被声明为

这一点也可以使用 Unity 中的一些类来说明。让我们看下一个示例。

```
using UnityEngine;
using System.Collections;
public class TestCode : MonoBehaviour {
public class Bike {
private float speed;
private int color;
public static void sayHello()
{
print ("Hello");
}
}
public void Start ()
{
Bike.sayHello();
}
}
```

在这个示例中，我们创建了一个类。这个类默认继承自。这个类包括，除其他外，对方法 Start 和 的定义。但是，默认情况下，这两个方法都是空的；这个

