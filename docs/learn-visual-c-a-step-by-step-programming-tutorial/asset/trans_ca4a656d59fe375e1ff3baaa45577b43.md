

## 示例 4-3

### 航班规划器

- 开始一个新项目。在本示例中，您为航空公司乘客选择目的地城市、座位位置和餐食偏好。

- 在窗体上放置一个列表框、两个组合框、三个标签和两个按钮。窗体应类似于此：

![](img/da3db8c23c9184c7b36b2733f0aad18a_414_0.png)

- 设置窗体和对象属性：

```
Form1:
Name frmPlanner
FormBorderStyle FixedSingle
StartPosition CenterScreen
Text Flight Planner
```

```
listBox1:
Name lstCities
Sorted True
```

```
comboBox1:
Name cboSeat
DropDownStyle DropDownList
```

```
comboBox2:
Name cboMeal
DropDownStyle Simple
Text [Blank]
```

(设置属性后，您可能需要调整此控件的大小)。

label1: Text 目的地城市
label2: Text 座位位置
label3: Text 餐食偏好
button1:
Name btnAssign
Text &分配
button2:
Name btnExit
Text E&退出

现在，窗体应如下所示：

![](img/da3db8c23c9184c7b36b2733f0aad18a_415_0.png)

- 在 frmPlanner_Load 方法中使用此代码：

```
private void frmFlight_Load(object sender, EventArgs e) {
    // Add city names to list box
    lstCities.Items.Clear();
    lstCities.Items.Add("San Diego");
    lstCities.Items.Add("Los Angeles");
    lstCities.Items.Add("Orange County");
    lstCities.Items.Add("Ontario");
    lstCities.Items.Add("Bakersfield");
    lstCities.Items.Add("Oakland");
    lstCities.Items.Add("Sacramento");
    lstCities.Items.Add("San Jose");
    lstCities.Items.Add("San Francisco");
    lstCities.Items.Add("Eureka");
    lstCities.Items.Add("Eugene");
    lstCities.Items.Add("Portland");
    lstCities.Items.Add("Spokane");
    lstCities.Items.Add("Seattle");
    lstCities.SelectedIndex = 0;
    // Add seat types to first combo box
    cboSeat.Items.Add("Aisle");
    cboSeat.Items.Add("Middle");
    cboSeat.Items.Add("Window");
    cboSeat.SelectedIndex = 0;
    // Add meal types to second combo box
    cboMeal.Items.Add("Chicken");
    cboMeal.Items.Add("Mystery Meat");
    cboMeal.Items.Add("Kosher");
    cboMeal.Items.Add("Vegetarian");
    cboMeal.Items.Add("Fruit Plate");
    cboMeal.Text = "No Preference";
}
```

此代码仅初始化列表框和两个组合框的列表框部分。

- 在 btnAssign_Click 事件中使用此代码：

```
private void btnAssign_Click(object sender, EventArgs e) {
    // Build message box that gives your assignment string message;
    string message;
    message = "Destination: " + lstCities.Text + "\r\n";
    message += "Seat Location: " + cboSeat.Text + "\r\n";
    message += "Meal: " + cboMeal.Text + "\r\n";
    MessageBox.Show(message, "Your Assignment", MessageBoxButtons.OK,
        MessageBoxIcon.Information);
}
```

单击“分配”按钮时，此代码通过连接选定的城市（来自列表框 lstCities）、座位选择（来自 cboSeat）和餐食偏好（来自 cboMeal）来形成消息框消息。

- 在 btnExit_Click 事件中使用此代码：

```
private void btnExit_Click(object sender, EventArgs e) {
    this.Close();
}
```

- 运行应用程序。这是我所做选择的屏幕：

![](img/da3db8c23c9184c7b36b2733f0aad18a_417_0.png)

![](img/da3db8c23c9184c7b36b2733f0aad18a_417_1.png)

并且，单击 **分配** 后，我看到：

保存项目（保存在 **LearnVCS/VCS Code\\Class 4** 文件夹中的 **示例 4-3** 文件夹里）。

## 课程回顾

完成本课程后，您应理解：

- 如何使用 MessageBox 对话框分配消息、图标和按钮
- 窗体、按钮、文本框、标签、复选框和单选按钮控件的有用属性、事件和方法
- 上述列出的控件可以和应该在哪里使用
- GroupBox 和 Panel 控件如何用于分组控件，特别是单选按钮
- 如何由单个事件方法处理多个事件
- ‘控件数组’的概念及其使用方法
- 如何使用列表框和组合框控件

## 练习问题 4

问题 4-1。消息框问题。构建一个应用程序，让您查看各种消息框的外观。允许选择图标、显示的按钮、默认按钮和输入消息。对显示的消息框中单击的按钮提供反馈。

问题 4-2。托盘问题。这是一张长 L 单位、宽 W 单位的纸板。每个角上切出一个边长为 X 单位的正方形：

![](img/da3db8c23c9184c7b36b2733f0aad18a_423_0.png)

如果剪掉四个阴影角并沿虚线将所得边向上折叠，就会形成一个托盘。构建一个应用程序，让用户输入长度 (L) 和宽度 (W)。让应用程序决定 X 应取何值，使托盘体积最大。使用第 3 章开发的 NumericTextBox 类进行输入。

问题 4-3。列表框问题。构建一个带有两个列表框的应用程序。从一个框中选择项目。单击按钮将所选项目移动到另一个列表框。如果随后在第二个列表框中双击某个项目，则将其返回到第一个框。

问题 4-4。组合框问题。构建一个带有 Simple 样式组合框的应用程序。用某种信息填充它。如果用户决定输入自己的选择（即，他们不选择列出的项目之一），则将该新项目添加到组合框的列表框部分。

## 练习 4

### 客户数据库输入屏幕

一家新的体育商店希望您为其客户数据库开发一个输入屏幕。所需输入信息如下：

- 1. 姓名
- 2. 年龄
- 3. 居住城市
- 4. 性别（男性或女性）
- 5. 活动（跑步、步行、骑自行车、游泳、滑雪和/或直排轮滑）
- 6. 运动水平（极限、高级、中级或初级）

设置屏幕，使得只需输入姓名和年龄（使用文本框）以及可能的城市（使用组合框）；所有其他输入应使用复选框和单选按钮设置。当信息屏幕填写完毕后，在消息框中显示汇总后的个人资料。使用面向对象编程来描述客户。此个人资料消息框应类似于此：

![](img/da3db8c23c9184c7b36b2733f0aad18a_426_0.png)

## 5. 对 Visual C# 工具箱的进一步探索

## 回顾与预览

在本课中，我们继续查看 Visual C# 工具箱中的工具。我们将查看一些输入工具、滚动条、图片框以及允许直接与驱动器、目录和文件交互的控件。

在示例中，您应该开始尽量减少对笔记的参考，自行完成应用程序的构建和编程。这将有助于您提升编程技能。

## 控件 Z 顺序

使用 Visual C# 构建 Windows 应用程序时，您会注意到，每当控件在窗体上占据相同空间时，一个控件位于另一个控件之上。窗体上控件的相对位置由所谓的 Z 顺序确定。

将每个控件放置在窗体上时，都会为其分配一个 Z 顺序值。最后放置的控件会覆盖先前放置的控件。在设计应用程序时，可以通过右键单击感兴趣的控件来更改 Z 顺序。将出现一个菜单。选择 BringToFront 将使该控件位于所有其他控件的‘前面’。相反，选择 SendToBack 将使该控件位于所有其他控件的‘后面’。

控件的 Z 顺序也可以在代码中更改。您为什么想要这样做？也许，窗体上有两个控件位于完全相同的位置，一个用于某个特定操作，另一个用于另一个操作。要将一个控件放在另一个控件前面，您需要更改 Z 顺序。BringToFront 和 SendToBack 方法完成此任务。对于名为 controlExample 的控件，完成此任务的代码是：controlExample.BringToFront();

或

```
controlName.SendToBack();
```

现在，让我们继续查看 Visual C# 工具箱，首先看看更多允许‘点击’选择的控件。

