

采用这种方法是可行的，但不推荐。类字段几乎总是声明为 `private`，以防止它们被意外损坏。当类外部的代码需要访问字段时，它通过公共方法（或者在属性的情况下，通过访问器）来完成。这确保了拥有这些字段的对象对所有对其所做的更改保持控制。

## 将属性作为参数传递

你可以将属性作为参数传递给方法。例如，以下代码示例中的第 8 行将 `Pet` 对象的 `Name` 属性作为参数传递给 `MessageBox.Show` 方法：

Show 方法：

```
1 // Create a Pet object.
2 Pet myDog = new Pet();
3
4 // Set the object's Name property.
5 myDog.Name = "Fido";
6
7 // Display the Name property.
8 MessageBox.Show(myDog.Name);
```

当你将属性作为参数传递给方法时，有一个限制：属性只能按值传递。如果你尝试将属性传递给 `ref` 或 `out` 参数，将发生错误。

教程 9-2 将引导你完成创建带有属性的类的过程。你将在一个简单的应用程序中使用该类，该应用程序创建该类的一个对象并测试其属性。

## 教程 9-2：
### 创建和使用 CellPhone 类

假设你为一家销售手机和无线服务的公司担任程序员。你的部门正在创建一个应用程序来管理公司的手机库存。你被要求创建一个表示手机的类。该类应保存有关手机的以下数据：

- 手机的品牌名称
- 手机的型号
- 手机的零售价格

该类应具有以下公共属性：

- Brand—一个 `string` 属性，用于存储手机的品牌名称
- Model—一个 `string` 属性，用于存储手机的型号
- Price—一个 `decimal` 属性，用于存储手机的零售价格

该类应具有以下私有字段：

- `_brand`—一个 `string`，作为 Brand 属性的后备字段
- `_model`—一个 `string`，作为 Model 属性的后备字段
- `_price`—一个 `decimal`，作为 Price 属性的后备字段

该类还应有一个用于初始化私有字段的构造函数。`_brand` 和 `_model` 字段将初始化为空字符串，`_price` 字段将初始化为值 0。

你在一个项目中创建 `CellPhone` 类，该项目将创建该类的一个对象并测试该对象的属性。该项目名为 `Cell Phone Test`，已为你预先创建；它位于 Student Sample Programs 的 Chap09 文件夹中。图 9-14 显示了应用程序的窗体。在运行时，你在文本框中输入示例手机数据，然后单击 Create Object 按钮。应用程序创建 CellPhone 类的一个对象，并将文本框中的数据分配给该对象的属性。然后，它在 brandLabel、modelLabel 和 priceLabel 控件中读取并显示该对象属性的值。

### 图 9-14 Cell Phone Test 应用程序的窗体

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_577_0.png)

createObjectButton exitButton

- 步骤 1：启动 Visual Studio。打开 Student Sample Programs 的 Chap09 文件夹中名为 Cell Phone Test 的项目。

- 步骤 2：单击 Visual Studio 菜单栏上的“项目”，然后选择“添加类...”。应出现“添加新项目”窗口。确保将“类”选为项目类型。将默认文件名更改为 CellPhone.cs，然后单击“添加”按钮。这会将名为 CellPhone.cs 的源代码文件添加到项目中。

- 步骤 3：CellPhone.cs 文件现在应在代码编辑器中显示。通过键入 Program 9-3 中的第 11-43 行，完成 CellPhone 类的代码。

- 步骤 4：在代码编辑器中打开 Form1.cs 文件。键入 Program 9-4 中第 20-44 行所示的 GetPhoneData 方法的注释和代码。请注意在第 23 行中，该方法具有一个名为 phone 的 CellPhone 参数。当我们调用此方法时，我们将一个 CellPhone 对象作为参数传递给它。GetPhoneData 方法的目的是读取用户在窗体的文本框中输入的数据，并将该数据存储在 CellPhone 对象的属性中。让我们来审查此代码：第 26 行：此语句声明一个名为 price 的局部 decimal 变量。在对该值执行输入验证时，此变量暂时保存用户为手机价格输入的值。第 29 行：此语句将 brandTextBox 控件的 Text 属性分配给 phone 对象的 Brand 属性。第 32 行：此语句将 modelTextBox 控件的 Text 属性分配给 phone 对象的 Model 属性。

第 35–43 行：第 35 行中的 if 语句调用 decimal.TryParse 方法，将 priceTextBox 控件的 Text 属性转换为 decimal，并将结果存储在 price 变量中。如果转换成功，第 37 行将 price 变量分配给 phone 对象的 Price 属性。如果转换不成功，第 42 行显示一条错误消息。

你可能会问，为什么此代码中需要 price 变量。为什么不直接将 phone.Price 属性作为第二个参数传递给第 35 行中的 decimal.TryParse 方法？原因是传递给 decimal.TryParse 方法的第二个参数是作为 out 参数传递的。请记住，你不能将属性传递给 ref 或 out 参数。因此，我们传递 price 变量，如果转换成功，则将 price 变量分配给 phone.Price 属性。

- 步骤 5：接下来，为 Button 控件创建 Click 事件处理程序。将视图切换到设计器中的 Form1 窗体。双击 createObjectButton 控件。这将在代码编辑器中打开 Form1.cs 文件，你将看到一个名为 createObjectButton_Click 的空事件处理程序。通过键入 Program 9-4 中第 48–57 行所示的代码来完成事件处理程序。让我们来审查此代码：

第 49 行：此语句在内存中创建一个 CellPhone 对象，由名为 myPhone 的变量引用。

第 52 行：此语句调用 GetPhoneData 方法，将 myPhone 对象作为参数传递。

第 55–57 行：这些语句在 brandLabel、modelLabel 和 priceLabel 控件中显示 myPhone 对象的 Brand、Model 和 Price 属性的值。

- 步骤 6：将视图切换回设计器中的 Form1 窗体，然后双击 exitButton 控件。在代码编辑器中，你将看到一个名为 exitButton_Click 的空事件处理程序。通过键入 Program 9-4 中第 62–63 行所示的代码来完成事件处理程序。

- 步骤 7：保存项目。然后，按键盘上的 [key icon] 或单击工具栏上的“开始调试”按钮 [icon] 来编译并运行应用程序。当应用程序运行时，在 TextBox 控件中输入一些示例数据，然后单击“创建对象”按钮。你应该看到输入的值显示在 brandLabel、modelLabel 和 priceLabel 控件中。完成后，单击“退出”按钮。

### 程序 9-3 Cell Phone Test 应用程序中 CellPhone.cs 文件的完整代码

```
1 using System;
2 using System.Collections.Generic;
3 using System.Linq;
4 using System.Text;
5 using System.Threading.Tasks;
6
7 namespace CellPhone_Test
8 {
9     class CellPhone
10    {
11       // Fields
12      private string _brand; // The phone's brand
13     private string _model;     // The phone's model
14     private decimal _price;    // Retail price
15
16     // Constructor
17     public CellPhone()
18     {
19         _brand = "";
20         _model = "";
21         _price = 0m;
22     }
23
24     // Brand property
25     public string Brand
26     {
27         get { return _brand; }
28         set { _brand = value; }
29     }
30
31     // Model property
32     public string Model
33     {
34         get { return _model; }
35         set { _model = value; }
36     }
37
38     // Price property
39     public decimal Price
40     {
41         get { return _price; }
42         set { _price = value; }
43     }
44 }
45
```

### 程序 9-4 Cell Phone Test 应用程序中 Form1 的完整代码

```
1  using System;
2  using System.Collections.Generic;
3  using System.ComponentModel;
4  using System.Data;
5  using System.Drawing;
6  using System.Linq;
7  using System.Text;
8  using System.Threading.Tasks;
9  using System.Windows.Forms;
10

11 namespace Cell_Phone_Test
12 {
13     public partial class Form1 : Form
14     {
15         public Form1()
16         {
17             InitializeComponent();
18         }
19

20         // The GetPhoneData method accepts a CellPhone object
21         // as an argument. It assigns the data entered by the
22         // user to the object's properties.
23         private void GetPhoneData(CellPhone phone)
```

