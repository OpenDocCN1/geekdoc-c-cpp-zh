

```
void setup()
{
  size(200, 200);

  Circle littleCircle;
  littleCircle = new Circle();
  littleCircle.column = 30;
  littleCircle.row = 50;
  littleCircle.diameter = 20;
}
```

我们可以将这三条语句背后的结果可视化为

![](img/d1536b76dc9068b304a24b0563beff53_544_0.png)

保存 ObjectsAndClasses 程序。我们将在下一节中继续使用它。

## 使用方法

返回到 ObjectsAndClasses 程序。现在三个属性已设置为我们想要的值，我们准备好使用每个 Circle 对象内置的 render() 方法（函数）来请求 littleCircle 对象在画布上绘制自身。这个 render() 方法是所谓实例方法的一个示例。我们也可以使用点表示法来创建对对象实例方法的调用：

```
littleCircle.render();
```

因此，我们的完整程序现在如下

```
void setup()
{
  size(200, 200);

  Circle littleCircle;
  littleCircle = new Circle();

  littleCircle.column = 30;
  littleCircle.row = 50;
  littleCircle.diameter = 20;

  littleCircle.render();
}
```

```
class Circle
{
  int column;
  int row;
  int diameter;

  void render()
  {
    ellipse(column, row, diameter, diameter);
  }
}
```

当我们运行此程序时，现在会在画布上看到以下输出：

![](img/d1536b76dc9068b304a24b0563beff53_545_0.png)

因此，类型为 Circle 的 littleCircle 对象已成功创建（实例化），其属性实例变量已初始化，并且已成功响应我们对其 render() 实例方法的调用，在画布上绘制了自身。

保存 ObjectsAndClasses 程序。我们将在下一节中继续使用它。

## 定义构造函数

返回到 ObjectsAndClasses 程序。正如我们所学，包含 new 运算符的语句对于实际创建（实例化）类型为 Circle 的单个 littleCircle 对象是必要的。让我们仔细看一下这个语句。请注意，该语句中 new 运算符之后的部分看起来很像函数调用：

```
littleCircle = new Circle();
```

确实，这里正在发生非常类似于函数（方法）调用的事情。具体来说，这是 new 运算符对 Circle() 构造函数的调用。当我们的语句中执行 new 操作时，Processing 会调用 Circle() 构造函数。结果，为 littleCircle 对象分配内存，并将其实例变量初始化为默认值。

这个 Circle() 构造函数在哪里定义？当我们运行程序时当前被调用的 Circle() 构造函数是默认构造函数。如果我们自己没有定义构造函数，Processing 会自动为我们生成这个默认构造函数。但是，我们自己提供构造函数的显式定义实际上更好。

使用点表示法从类定义外部直接访问对象的属性变量违反了面向对象编程（OOP）中称为封装的基本原则。根据这一原则，我们确实应该将对象的属性变量视为封装在对象内部且不应被对象外部任何语句操作的“私有”变量。相反，我们应该使用构造函数来初始化属性实例变量。同样，我们应该只使用为此目的设计的实例方法来更改或检索属性实例变量的值。因此，根据封装原则，我们不应该操作封装在 littleCircle 对象内部的属性实例变量。然而，这正是我们目前通过 setup() 函数中的以下语句所做的事情

```
littleCircle.column = 30;
littleCircle.row = 50;
littleCircle.diameter = 20;
```

相反，我们应该为 Circle 类定义并使用我们自己的构造函数。然后，我们可以使用这个构造函数将 Circle 对象的实例变量初始化为我们选择的任何特定值，而不是由默认 Circle() 构造函数分配的默认值。

定义构造函数的头部与定义函数的头部类似，只是不指定返回类型。构造函数的头部中甚至不应出现 void 关键字。因此，我们以构造函数的名称开始头部，该名称始终与类名相同。此外，与函数不同，构造函数名称的首字母始终大写。构造函数通常定义在类中声明的任何实例变量之后，以及将在类中定义的任何实例方法之前。因此，我们可以通过将以下内容插入类中来开始构造函数定义：

```
class Circle
{
  int column;
  int row;
  int diameter;

  Circle
  void render()
  {
    ellipse(column, row, diameter, diameter);
  }
}
```

现在，让我们为这个构造函数声明参数。我们希望能够使用这个构造函数来指定要分配给类中三个属性实例变量（column、row 和 diameter）的初始值。因此，我们需要定义三个参数变量，每个对应这三个属性实例变量之一。与函数一样，我们将这些参数变量的声明放在构造函数的头部中：

```
Circle(int columnInitial, int rowInitial, int diameterInitial)
```

因此，构造函数的头部与函数（方法）的头部非常相似，但在几个方面也有所不同：

- 类的构造函数始终与类本身具有 *相同的名称*。
- 构造函数名称中的首字母始终 *大写*。
- 尽管构造函数不返回值，但在构造函数的定义中我们不使用 *void* 关键字。

我们新构造函数的头部已完成。

现在我们可以定义构造函数的主体。这里是我们将属性变量初始化为所需值的地方。在这种情况下，我们将使用三个参数来初始化每个实例变量：

```
Circle(int columnInitial, int rowInitial, int diameterInitial)
{
    column = columnInitial;
    row = rowInitial;
    diameter = diameterInitial;
}
```

我们的类定义现在如下

```
class Circle
{
    int column;
    int row;
    int diameter;

    Circle(int columnInitial, int rowInitial, int diameterInitial)
    {
        column = columnInitial;
        row = rowInitial;
        diameter = diameterInitial;
    }
}
```

```
void render()
{
    ellipse(column, row, diameter, diameter);
}
```

现在，让我们返回到 setup() 函数。我们看到以下语句中出现了下划线：

```
littleCircle = new Circle();
```

对应的错误消息是

构造函数 "Circle()" 不存在

此消息出现的原因是，一旦我们自己声明构造函数，Processing 就不再创建我们当前在此语句中调用的无参数默认 Circle() 构造函数。相反，我们需要使用我们已定义的构造函数，该构造函数期望三个参数，每个参数对应构造函数头部中定义的三个参数变量之一：

```
Circle(int columnInitial, int rowInitial, int diameterInitial)
```

因此，我们需要在对 Circle() 构造函数的调用中为 littleCircle 对象的 column、row 和 diameter 提供三个 int 参数：

```
littleCircle = new Circle(30, 50, 20);
```

结果，构造函数调用中的参数列表与构造函数方法头部中的参数列表现在匹配。因此，下划线和错误消息消失。

我们的新构造函数定义用于执行初始化对象属性实例变量的工作：

```
Circle(int columnInitial, int rowInitial, int diameterInitial)
{
    column = columnInitial;
    row = rowInitial;
    diameter = diameterInitial;
}
```

因此，我们不再需要使用点表示法从 littleCircle 对象外部操作属性变量。让我们删除 setup() 函数中违反封装原则的这三条语句：

```
littleCircle.column = 30;
littleCircle.row = 50;
littleCircle.diameter = 20;
```

