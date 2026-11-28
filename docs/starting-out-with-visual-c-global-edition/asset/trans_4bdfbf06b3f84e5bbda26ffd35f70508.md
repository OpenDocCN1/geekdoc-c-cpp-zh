

```
24 {
25     // Temporary variable to hold the price.
26     decimal price;
27
28     // Get the phone's brand.
29     phone.Brand = brandTextBox.Text;
30
31     // Get the phone's model.
32     phone.Model = modelTextBox.Text;
33
34     // Get the phone's price.
35     if (decimal.TryParse(priceTextBox.Text, out price))
36     {
37         phone.Price = price;
38     }
39     else
40     {
41         // Display an error message.
42         MessageBox.Show("Invalid price");
43     }
44 }
45
46 private void createObjectButton_Click(object sender, EventArgs e)
47 {
48     // Create a CellPhone object.
49     CellPhone myPhone = new CellPhone();
50
51     // Get the phone data.
52     GetPhoneData(myPhone);
53
54     // Display the phone data.
55     brandLabel.Text = myPhone.Brand;
56     modelLabel.Text = myPhone.Model;
57     priceLabel.Text = myPhone.Price.ToString("c");
58 }
59
60 private void exitButton_Click(object sender, EventArgs e)
61 {
62     // Close the form.
63     this.Close();
64 }
65
66 }
```

## 只读属性

有时，将属性设为只读很有用。只读属性可以读取，但不能修改。如果需要将属性设为只读，只需不为该属性编写 set 访问器即可。以下 Circle 类展示了一个示例：

```
1 class Circle
2 {
3     // Field
4     private double _diameter;
5
6     // Constructor
7     public Circle()
8     {
9         _diameter = 0.0;
10    }
11
12    // Diameter property
13    public double Diameter
14    {
15        get { return _diameter; }
16        set { _diameter = value; }
17    }
18
19    // Radius property (read-only)
20    public double Radius
21    {
22        get { return _diameter / 2; }
23    }
24 }
```

此类包含两个属性：Diameter（定义在第 13–17 行）和 Radius（定义在第 20–23 行）。请注意，Radius 属性具有 get 访问器，但没有 set 访问器。Radius 属性是只读的。因此，如果我们创建 Circle 类的对象，可以获取 Radius 属性的值，但如果尝试向 Radius 属性赋值，将会发生错误。

## 避免陈旧数据

在前面展示的 Circle 类示例中，请注意，Radius 属性不像 Diameter 属性那样拥有自己的支持字段。相反，Radius 属性的 get 访问器返回一个计算的值。半径不会存储在字段中，因为圆的半径取决于圆的直径。如果将直径和半径都存储在各自的字段中，那么一旦直径字段发生更改，半径字段就会变得不正确。

当字段的值紧密依赖于其他数据，而该字段在其他数据更改时未更新，则称该字段已变为陈旧。在设计类时，应注意不要在字段中存储任何可能变为陈旧的计算数据。相反，应提供一个只读属性或方法，以返回计算的值。

## 自动属性

有时，一个属性只是获取和设置支持字段的值，而不执行任何其他操作。例如，回想本节前面讨论过的 Pet 类。该类具有一个 Name 属性，用于获取和设置名为 _name 的支持字段的值。以下是 Pet 类中的相关代码：

```
private string _name;

public string Name
{
    get
    {
        return _name;
    }
    set
    {
        _name = value;
    }
}
```

C# 语言中一项相对较新的功能，称为自动属性，可以大大简化此类代码。自动属性允许你创建简单的属性，而无需声明支持字段，也无需编写获取和设置属性值的代码。以下是将 Pet 类中的 Name 属性编写为自动属性的示例：

```
public string Name
{
    get;
    set;
}
```

以这种方式编写属性时，C# 编译器会自动创建一个隐藏的支持字段，以及 get 和 set 方法的代码。事实上，大多数程序员更喜欢编写更短的属性版本，如下所示：

```
public string Name { get; set; }
```

如果要将自动属性初始化为特定值，可以按以下方式进行：

```
public string Name { get; set; } = "Fido";
```

此代码创建一个 Name 属性，并将其初始化为值“Fido”。

为了说明自动属性如何简化代码，请比较之前展示的包含 25 行代码的 Pet 类版本，与这里展示的仅包含 5 行代码的版本。

```
1 class Pet
2 {
3     // Name property
4     public string Name { get; set; } = "";
5 }
```

## 只读自动属性

如果在自动属性中省略 set 关键字，则该属性将变为只读。以下是如何将 Pet 类的 Name 属性设为只读的示例：

```
1 class Pet
2 {
3     // Name property
4     public string Name { get; } = "Fido";
5 }
```

在此示例中，Name 属性初始化为值“Fido”。我们可以获取属性的值，但不能设置属性的值。如果需要，可以在类构造函数中为只读自动属性赋值，如下所示：

```
1 class Pet
2 {
3     // Constructor
4     public Pet()
5     {
6         Name = "Fido";
7     }
8
9     // Name property
10    public string Name { get; }
11 }
```

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_582_0.png)

## 检查点

- 9.6 什么是属性？
- 9.7 将属性作为参数传递给方法时，有一个限制。是什么？
- 9.8 如何将属性设为只读？
- 9.9 如果尝试向只读属性赋值，会发生什么？
- 9.10 什么是陈旧数据？

## 9.3 参数化构造函数和重载

**概念：** 接受参数的构造函数称为参数化构造函数。一个类可以有同一方法的多个版本，这些版本称为重载方法。

构造函数可以像其他方法一样接受参数。接受参数的构造函数称为参数化构造函数，因为它具有参数变量。当类具有参数化构造函数时，你可以在创建对象时向构造函数传递初始化值。在教程 9-3 中，你将编写一个模拟银行账户的类。该类的构造函数将接受一个指定账户起始余额的参数。

### 教程 9-3：创建和使用 BankAccount 类

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_583_0.png)

在本教程中，你将编写一个名为 `BankAccount` 的类，用于模拟银行账户。创建类的实例时，你将账户的起始余额作为参数传递给构造函数。该类将具有一个 `Deposit` 方法，用于向余额添加金额，以及一个 `Withdraw` 方法，用于从余额中减去金额。该类还将具有一个只读 `Balance` 属性，用于报告账户的余额。

`BankAccount` 类是 **账户模拟器** 应用程序的一部分，该应用程序已为你预先创建。图 9-15 显示了应用程序的窗体。当完成的应用程序运行时，它会创建一个起始余额为 $1,000.00 的 `BankAccount` 对象。余额在 `balanceLabel` 控件中显示。如果要存款，可以将金额输入到 `depositTextBox` 中，然后单击 `Deposit` 按钮。如果要取款，可以将金额输入到 `withdrawTextBox` 中，然后单击 `Withdraw` 按钮。每次执行这些操作之一时，都会显示新的账户余额。

**图 9-15** 账户模拟器应用程序的窗体

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_583_1.png)

- 步骤 1：启动 Visual Studio。在 Student Sample Programs 的 Chap09 文件夹中打开名为 Account Simulator 的项目。
- 步骤 2：单击 Visual Studio 菜单栏上的“项目”，然后选择“添加类...”。应该会出现“添加新项目”窗口。确保“类”被选为项目类型。将默认文件名更改为 BankAccount.cs，然后单击“添加”按钮。这会将名为 BankAccount.cs 的源代码文件添加到项目中。
- 步骤 3：BankAccount.cs 文件现在应已在代码编辑器中显示。通过输入 Program 9-5 中的第 11–36 行来完成 BankAccount 类的代码。让我们仔细看看代码：第 12 行：此语句声明一个名为 _balance 的私有 decimal 字段。_balance 字段是 Balance 属性的支持字段。第 15–18 行：这些行是参数化类构造函数。创建类的实例时，指定账户起始余额的参数会被传递到 startingBalance 参数。在第 17 行，startingBalance 参数被赋值给 _balance 字段。第 21–24 行：这是 Balance 属性的代码。请注意，该属性没有 set 访问器，因此是只读的。第 27–30 行：这是 Deposit 方法，它接受一个 decimal 参数，并将该参数添加到 _balance 字段。第 33–36 行：这是 Withdraw 方法，它接受一个 decimal 参数，并从 _balance 字段中减去该参数。
- 步骤 4：在代码编辑器中打开 Form1.cs 文件。输入 Program 9-6 中第 15 和 16 行所示的注释和声明。第 16 行的语句执行以下操作：
  - 它创建 BankAccount 类的一个对象，将值 1000 作为参数传递给构造函数。
  - 它将对该对象的引用赋值给名为 account 的字段。

由于 account 变量被声明为字段，Form1 类中的所有方法都可以访问它。
- 步骤 5：接下来，为窗体创建一个 Load 事件处理程序。Load 事件处理程序在 balanceLabel 控件中显示账户余额。将视图切换到设计器中的 Form1 窗体，双击窗体中不包含控件的任何部分。这将打开代码编辑器，你将看到一个名为 Form1_Load 的空事件处理程序。通过输入 Program 9-6 中第 25 和 26 行所示的代码来完成事件处理程序。请注意，第 26 行使用 ToString 方法将 account 对象的 Balance 属性格式化为货币，并将结果赋值给 balanceLabel 控件的 Text 属性。
- 步骤 6：现在为 Button 控件创建 Click 事件处理程序。将视图切换回设计器中的 Form1 窗体，双击 depositButton 控件。这将打开代码编辑器，你将看到一个名为 depositButton_Click 的空事件处理程序。通过输入 Program 9-6 中第 31–49 行所示的代码来完成事件处理程序。让我们看看代码：第 31 行：此语句声明一个名为 amount 的局部 decimal 变量。它保存用户希望存入的金额。第 34–49 行：第 34 行中的 if 语句调用 decimal.TryParse 方法，将 depositTextBox 控件的 Text 属性转换为 decimal，并

