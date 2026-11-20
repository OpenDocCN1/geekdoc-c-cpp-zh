

同样，请确保声明语句位置正确，以便作用域得当。完成这些赋值后，检查每个 Checked 属性的代码已缩减为以下几行：

```csharp
for (int i = 0; i < 10; i++)
{
    if (myCheck[i].Checked)
    {
        [do these 30 lines of code]
    }
}
```

320 行代码已缩减为约 45 行（包括所有声明），代码维护现在也容易多了。

显然，使用控件数组并非必要，但它们确实有其优势。你将在课程示例和练习中开始看到此类数组，因此应该了解其用法。

## 示例 4-2
## 披萨订单

- 新建一个项目。我们将构建一个表单，用户只需单击复选框和单选按钮即可输入披萨订单。我们构建的披萨将由 Pizza 类描述。由于这是首个使用类和对象构建的示例，请仔细研究，以了解面向对象编程（OOP）的应用。

- 绘制三个组框。在第一个组框中绘制三个单选按钮，在第二个中绘制两个单选按钮，在第三个中绘制六个复选框。在窗体上绘制两个单选按钮。添加两个按钮。使布局大致如下所示。

![](img/da3db8c23c9184c7b36b2733f0aad18a_396_0.png)

- 设置窗体及每个控件的属性。

### Form1:

| 属性 | 值 |
|----------|-------|
| Name | frmPizza |
| FormBorderStyle | FixedSingle |
| StartPosition | CenterScreen |
| Text | 披萨订单 |

### groupBox1:

| 属性 | 值 |
|----------|-------|
| Text | 尺寸 |

### groupBox2:

| 属性 | 值 |
|----------|-------|
| Text | 饼皮类型 |

### groupBox3:

| 属性 | 值 |
|----------|-------|
| Text | 配料 |

### radioButton1:

| 属性 | 值 |
|----------|-------|
| Name | rdoSmall |
| Checked | True |
| Text | 小号 |

### radioButton2:

| 属性 | 值 |
|----------|-------|
| Name | rdoMedium |
| Text | 中号 |

### radioButton3:

| 属性 | 值 |
|----------|-------|
| Name | rdoLarge |
| Text | 大号 |

### radioButton4:

| 属性 | 值 |
|----------|-------|
| Name | rdoThin |
| Checked | True |
| Text | 薄饼皮 |

### radioButton5:

| 属性 | 值 |
|----------|-------|
| Name | rdoThick |
| Text | 厚饼皮 |

### radioButton6:

| 属性 | 值 |
|----------|-------|
| Name | rdoIn |
| Checked | True |
| Text | 堂食 |

### radioButton7:

| 属性 | 值 |
|----------|-------|
| Name | rdoOut |
| Text | 外带 |

### checkBox1:

| 属性 | 值 |
|----------|-------|
| Name | chkCheese |
| Text | 额外奶酪 |

### checkBox2:

| 属性 | 值 |
|----------|-------|
| Name | chkMushrooms |
| Text | 蘑菇 |

### checkBox3:

| 属性 | 值 |
|----------|-------|
| Name | chkOlives |
| Text | 黑橄榄 |

### checkBox4:

| 属性 | 值 |
|----------|-------|
| Name | chkOnions |
| Text | 洋葱 |

### checkBox5:

| 属性 | 值 |
|----------|-------|
| Name | chkPeppers |
| Text | 青椒 |

### checkBox6:

| 属性 | 值 |
|----------|-------|
| Name | chkTomatoes |
| Text | 番茄 |

### button1:

| 属性 | 值 |
|----------|-------|
| Name | btnBuild |
| Text | &生成披萨 |

### button2:

| 属性 | 值 |
|----------|-------|
| Name | btnExit |
| Text | &退出 |

现在窗体应如下所示：

![](img/da3db8c23c9184c7b36b2733f0aad18a_398_0.png)

- 向项目中添加一个名为 Pizza.cs 的类。为该类使用以下代码：

```csharp
class Pizza
{
    public String PizzaSize;
    public String PizzaCrust;
    public String PizzaWhere;
    public String[] PizzaTopping = new String[6];
    public Pizza()
    {
        this.PizzaSize = "Small";
        this.PizzaCrust = "Thin Crust";
        this.PizzaWhere = "Eat In";
        this.PizzaTopping[0] = "";
        this.PizzaTopping[1] = "";
        this.PizzaTopping[2] = "";
        this.PizzaTopping[3] = "";
        this.PizzaTopping[4] = "";
        this.PizzaTopping[5] = "";
    }
}

public String DescribePizza()
{
    String s;
    // This procedure builds a string that describes the pizza s = this.PizzaWhere + "\\n\\n";
    s += this.PizzaSize + " Pizza\\n\\n";
    s += this.PizzaCrust + "\\n\\n";
    // Check each topping using the array we set up for (int i = 0; i < 6; i++)
    {
        if (!this.PizzaTopping[i].Equals(""))
        {
            s += this.PizzaTopping[i] + "\\n\\n";
        }
    }
    return (s);
}
```

Pizza 类具有多个属性：PizzaSize、PizzaCrust、PizzaWhere 和 PizzaTopping（一个数组）。方法 DescribePizza 会形成一个描述披萨的字符串变量。在此方法中，通过连接披萨尺寸、饼皮类型和用餐地点来建立字符串（回顾 \n 是表示“回车”的序列，它将每条订购信息放在单独一行上）。接下来，代码会遍历六种配料，并将任何非空白信息添加到字符串中。

- 窗体级作用域变量声明：Pizza myPizza；

```csharp
CheckBox[] topping = new CheckBox[6];
bool loading = true;
```

这使 myPizza 对象在窗体范围内全局可用。复选框控件数组将帮助我们确定选定了哪些配料。如前所述，使用复选框和单选按钮时，常使用“控件数组”。loading 变量在 Visual C# 中经常使用，以避免在创建窗体时触发事件过程。

- 在 Form_Load 过程中使用以下代码。这将构建初始披萨对象。

```csharp
private void frmPizza_Load(object sender, EventArgs e) {
    myPizza = new Pizza();
    // Define an array of topping check boxes
    topping[0] = chkCheese;
    topping[1] = chkMushrooms;
    topping[2] = chkOlives;
    topping[3] = chkOnions;
    topping[4] = chkPeppers;
    topping[5] = chkTomatoes;
    loading = false;
}
```

在此处，构建 myPizza 对象。topping 变量被设置为各自的复选框。执行此过程后，loading 变量设置为 false。

- 使用以下代码为三组单选按钮中的每一组定义单个 CheckedChanged 事件。如有必要，请复习执行此操作的过程：为组中第一个按钮创建方法时分配方法名称。然后，对于后续按钮，从特定控件的属性窗口事件列表中选择方法名称。

```csharp
private void rdoSize_CheckedChanged(object sender, EventArgs e) {
    if (!loading)
    {
        myPizza.PizzaSize = ((RadioButton) sender).Text;
    }
}
```

```csharp
private void rdoCrust_CheckedChanged(object sender, EventArgs e) {
    if (!loading)
    {
        myPizza.PizzaCrust = ((RadioButton) sender).Text;
    }
}
```

```csharp
private void rdoWhere_CheckedChanged(object sender, EventArgs e) {
    if (!loading)
    {
        myPizza.PizzaWhere = ((RadioButton) sender).Text;
    }
}
```

在这些过程中的每一个中，当单选按钮的 Checked 属性更改时，相应按钮的 Text 值会加载到披萨对象的相应属性中。请注意，如果 loading 为 true，则不会执行这些过程中的任何一个。之所以需要这样做，是因为在 Visual C# 构建窗体时，Pizza 对象尚不存在，尝试设置属性时会发生错误。

- 在 btnBuild_Click 事件中使用以下代码。

```csharp
private void btnBuild_Click(object sender, EventArgs e) {
    // This method builds a message box that displays your pizza type for (int i = 0; i < 6; i++)
    {
        if (topping[i].Checked)
        {
            myPizza.PizzaTopping[i] = topping[i].Text;
        }
        else
        {
            myPizza.PizzaTopping[i] = "";
        }
    }
    MessageBox.Show(myPizza.DescribePizza(), "Your Pizza", MessageBoxButtons.OK);
}
```

这会遍历六个配料复选框（由我们的 Topping 数组定义）并设置 myPizza 对象属性。然后代码会在消息框中显示披萨订单（使用对象的 DescribePizza 方法）。

- 在 btnExit_Click 事件中使用以下代码。

```csharp
private void btnExit_Click(object sender, EventArgs e) {
    this.Close();
}
```

- 运行应用程序。注意不同选择按钮在各自组中的工作方式。以下是我运行时的一些选择（我最喜欢的披萨）：

![](img/da3db8c23c9184c7b36b2733f0aad18a_401_0.png)

![](img/da3db8c23c9184c7b36b2733f0aad18a_402_0.png)

然后，当我单击 Build Pizza 时，我看到：

保存你的项目（保存在 LearnVCS\VCS Code\Class 4 文件夹的 Example 4-2 文件夹中）。

如果你有时间，尝试这些修改：

- A. 添加一个新的程序按钮，将订单表单重置为初始默认值。你需要重新初始化披萨对象，将所有复选框重置为未选中状态，并将所有三组单选按钮重置为默认值。

- B. 修改 Pizza 类代码，以便在未选择任何配料时，订单表单上显示消息“Cheese Only”。你需要想出一种方法来判断是否没有复选框被选中。

