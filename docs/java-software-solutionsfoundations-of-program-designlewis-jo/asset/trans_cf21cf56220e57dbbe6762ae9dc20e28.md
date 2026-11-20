

常量可以声明为公共可见性，因为这不会违反封装。由于常量的值不能更改，其他对象直接访问它通常不是问题。

- 修饰符以以下方式影响方法和变量：
- a. 公共方法称为对象的服务方法，因为它定义了对象提供的服务。
- b. 私有方法称为支持方法，因为它不能从对象外部调用，并且用于支持类中其他方法的活动。
- c. 公共变量是客户端可以直接访问和修改的变量。这明确违反了封装原则，因此应避免。
- d. 私有变量是只能从类内部访问和修改的变量。变量几乎总是声明为私有可见性。

### 4.4 方法的结构

虽然方法是在类中定义的，但它是通过特定对象调用的，以指示正在影响该类的哪个对象。例如，Student类可能定义计算学生平均绩点（GPA）的操作，但该操作是通过特定的Student对象调用的，以计算该学生的GPA。此规则的例外是静态方法的调用（参见第3章），它是通过类名执行的，不影响任何特定对象。

被调用的方法可能会返回一个值，这意味着它计算一个值并将该值提供给调用方法。调用方法通常将调用及其返回值作为更大表达式的一部分来使用。

显式return语句用于指定从方法返回的值。返回值的类型必须与方法定义中指定的返回类型匹配。

具有非void返回类型的方法需要return语句。不返回值的方法可以使用不带表达式的return语句，但这不是必须的。一个方法中只应使用一个return语句。

实际参数是在调用方法时发送到该方法的值。形式参数是方法声明标题中的相应变量；它采用实际参数的值，以便可以在方法内部使用。

SR 4.21 以下代码实现了请求的getFaceDown方法。:

```
//--------------------------------------------------
// Face down value accessor.
//--------------------------------------------------
public int getFaceDown()
{
   return (MAX + 1) - faceValue;
}
```

SR 4.22 在Transactions程序中

- a. 创建了三个Account对象。
- b. 在acct2对象上调用withdraw方法时，传递了两个参数（实际参数）。
- c. 在acct3对象上调用addInterest方法时，没有传递参数（实际参数）。

SR 4.23 getBalance方法是经典的访问器方法。也可以将toString方法归类为访问器，因为它返回关于对象的信息。deposit、withdraw和addInterest方法都同时提供修改器和访问器功能，因为它们可以用于更改账户余额，并且还返回更改后的余额值。上述提到的所有方法都是服务方法——它们都具有公共可见性并为客户端提供服务。

### 4.5 构造函数再探

SR 4.24 构造函数是对象中的特殊方法，用于在实例化对象时初始化该对象。

SR 4.25 构造函数与其类同名，并且不返回值。

### 4.6 图形对象

SR 4.26 SmilingFace程序中创建的面板的“内容”在SmilingFacePanel类中定义。

SR 4.27 在SmilingFace程序中，当面板对象SmilingFacePanel实例化时，面板对象的paintComponent方法会自动调用。

SR 4.28 向微笑脸添加一副眼镜有多种方法。以下代码插入在绘制鼻子和嘴巴的代码之后，是一种方法。

```
page.drawOval (BASEX+17, BASEY+23, 21, 21); // glasses
page.drawOval (BASEX+42, BASEY+23, 21, 21);
page.drawLine (BASEX+3, BASEY+27, BASEX+17, BASEY+27);
page.drawLine (BASEX+62, BASEY+27, BASEX+76, BASEY+27);
page.drawLine (BASEX+39, BASEY+29, BASEX+42, BASEY+29);
```

SR 4.29 以下代码实现了请求的构造函数：

```
//--------------------------------------------------
// Constructor: Sets up this circle with the
// specified values.
//--------------------------------------------------
public Circle (Color shade, int upperX, int upperY)
{
diameter = (int) (Math.random() * 180) + 20;
color = shade;
x = upperX;
y = upperY;
}
```

在Circle类中定义和使用180和20的常量可能更好，或者也许可以从客户端将这些值作为参数传递给构造函数。

### 4.7 图形用户界面

SR 4.30 事件通常表示用户操作。设置监听器对象以侦听来自特定组件的某个事件。

SR 4.31 不，我们不能向任何组件添加任何监听器。每个组件生成一组特定的事件，只有这些类型的监听器才能添加到组件中。

### 4.8 按钮

SR 4.32 当按钮被推动时，JButton对象生成一个动作事件。发生这种情况时，与该按钮关联的动作监听器的actionPerformed方法会被调用。

SR 4.33 要更改PushCounterPanel类，使其不再显示按钮被推动次数的计数，而是显示计数“轨迹”，可以按如下方式定义PushCounterPanel类的新实例变量：

```
private String display = "0";
```

然后将actionPerformed方法中的代码更改为：

```
count++;
display = display + count;
label.setText("Pushes: " + display);
```

### 4.9 文本字段

在Fahrenheit程序中，当用户在界面的文本框中输入一个数字并按Enter（或Return）键时，文本字段组件会生成一个动作事件。正在侦听该事件的TempListener类通过从文本框获取文本、将文本转换为表示给定华氏温度的整数、计算相应的摄氏温度并将其保存到resultLabel来做出反应。然后resultLabel的内容会显示在屏幕上。

要更改FahrenheitPanel类，首先从类中删除outputLabel，因为它不再需要。然后，将设置结果标签的代码更改为：

```
String hold = text + " degrees Fahrenheit = ";
hold += celsiusTemp + " degrees Celsius";
resultLabel.setText (hold);
```

## 第5章 条件语句和循环

### 5.1 布尔表达式

程序中的控制流决定了在给定运行中将执行哪些程序语句。

每个条件语句和循环都基于一个布尔条件，该条件的值为true或false。

相等运算符是等于（==）和不等于（!=）。关系运算符是小于（<）、小于或等于（<=）、大于（>）和大于或等于（>=）。逻辑运算符是非（!）、与（&&）和或（||）。

SR 5.4 假设给定的声明，值为：a. true，b. true，c. false，d. true，e. true，f. true，g. true，h. false，i. true，j. true

SR 5.5 真值表是一个表格，显示在给定所有可能的变量和条件组合时，布尔表达式的所有可能结果。

SR 5.6 真值表是：

| value > 0 | done | !done | (value > 0) || !done |
|---|---|---|---|
| true | true | false | true |
| true | false | true | true |
| false | true | false | false |
| false | false | true | true |

SR 5.7 真值表是：

| c1 | c2 | !c1 | !c2 | c1 && c2 | !c1 && c2 | c1 && !c2 || !c1 && c2 |
|---|---|---|---|---|---|---|
| true | true | false | false | false | false | false |
| true | false | false | true | true | false | true |
| false | true | true | false | false | true | true |
| false | false | true | true | false | false | false |

### 5.2 if语句

SR 5.8 基于给定的假设，输出将是：

- a. red white yellow
- b. blue yellow
- c. blue yellow

SR 5.9 块语句将多个语句组合在一起。当我们希望根据布尔条件执行多个操作时，使用它们来定义if语句或循环的主体。

SR 5.10 当if或else子句内部的语句是一个if语句时，就会发生嵌套if。嵌套if允许程序员做一系列决策。同样，嵌套循环是一个循环中的循环。

