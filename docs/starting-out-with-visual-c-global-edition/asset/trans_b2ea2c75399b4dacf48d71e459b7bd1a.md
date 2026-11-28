

```
Car myCar = new Car();
myCar.Make = "BMW";
myCar.Model = "2001";
myCar.Mileage = 70000;
myCar.Price = 15000;
myCar.Doors = 4;

// Create a Truck object for a used 2002 Toyota
// pickup with 40,000 miles, priced at $12,000,
// with four wheel drive.
myTruck = new Truck();
myTruck.Make = "Toyota";
myTruck.Model = "2002";
myTruck.Mileage = 40000;
myTruck.Price = 12000;
myTruck.Drive = "Four Wheel Drive";

// Create a SportUtility object for a used 2000
// Volvo with 30,000 miles, priced at $15,500,
// with a passenger capacity of 5.
mySUV = new SportUtility();
mySUV.Make = "Volvo";
mySUV.Model = "2000";
mySUV.Mileage = 30000;
mySUV.Price = 15500;
mySUV.Passengers = 5;

// Display data about the car.
MessageBox.Show(myCar.Make + " " + myCar.Make + " with " +
myCar.Mileage + " miles, priced at " +
myCar.Price.ToString("c") + ", with " + myCar.Doors +
" doors.");

// Display data about the truck.
MessageBox.Show(myTruck.Make + " " + myTruck.Make + " " +
" with " + myTruck.Mileage + " miles, priced at " +
myTruck.Price.ToString("c") + ", with " +
myTruck.Drive);

// Display data about the SUV.
MessageBox.Show(mySUV.Make + " " + mySUV.Make + " " +
mySUV.Mileage + " miles, priced at " +
mySUV.Price.ToString("c") + ", with " + mySUV.Passengers +
" passengers.");
}

private void exitButton_Click(object sender, EventArgs e)
{
// Close the form.
this.Close();
}
```

让我们逐行分析 createObjectsButton_Click 事件处理程序中的代码。第 24 行创建 Car 类的实例，由 myCar 变量引用。第 25–29 行向对象的 Make、Model、Mileage、Price 和 Doors 属性赋值。

第 34 行创建 Truck 类的实例，由 myTruck 变量引用。第 35–39 行向对象的 Make、Model、Mileage、Price 和 Drive 属性赋值。

第 44 行创建 SportUtility 类的实例，由 mySUV 变量引用。第 45–49 行向对象的 Make、Model、Mileage、Price 和 Passengers 属性赋值。

第 52–55 行在图 10-6 所示的最上方消息框中显示 myCar 对象的属性。第 58–61 行在图 10-6 所示的中间消息框中显示 myTruck 对象的属性。第 64–67 行在图 10-6 所示的底部消息框中显示 mySUV 对象的属性。

## 图 10-6 Car Truck SUV Demo 项目显示的消息框

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_635_0.png)

在教程 10-1 中，你将为储蓄账户创建一个基类，为定期存款证书创建一个派生类。

## 教程 10-1：创建和测试 SavingsAccount 和 CDAccount 类

Bank Financial Systems, Inc. 为银行和信用合作社开发金融软件。该公司正在开发一个管理客户账户的新系统。你的任务之一是开发一个表示储蓄账户的类。此类对象必须持有的数据为

- 账户号码
- 利率
- 账户余额

你还必须开发一个表示定期存款证书（CD）账户的类。此类对象必须持有的数据为

- 账户号码
- 利率
- 账户余额
- 账户到期日

在分析这些要求时，你意识到 CD 账户实际上是储蓄账户的专用版本。表示 CD 的类将持有与表示储蓄账户的类相同的所有数据，外加一个用于到期日的额外属性。你决定创建一个 SavingsAccount 类来表示储蓄账户，然后创建一个名为 CDAccount、从 SavingsAccount 派生的类来表示 CD 账户。

为测试这些类，你将在一个应用程序中使用它们，该应用程序允许用户输入有关 CD 账户的数据，创建 CDAccount 类的对象，将对象的属性设置为用户输入的数据，然后显示对象的数据。该应用程序的窗体（已为你创建）如图 10-7 所示。

## 图 10-7 CD Account Test 应用程序的窗体

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_636_0.png)

步骤 1：启动 Visual Studio。打开 Student Sample Programs 的 Chap10 文件夹中名为 CD Account Test 的项目。

步骤 2：单击 Visual Studio 菜单栏上的 Project，然后选择 Add Class...。Add New Item 窗口应出现。确保将 Class 选为项目类型。将默认文件名更改为 SavingsAccount.cs，然后单击 Add 按钮。这会将名为 SavingsAccount.cs 的源代码文件添加到项目中。

步骤 3：SavingsAccount.cs 文件现在应在代码编辑器中显示。通过键入 Program 10-3 中的第 11–43 行来完成 SavingsAccount 类的代码。类代码非常简单直接。它声明了名为 AccountNumber、InterestRate 和 Balance 的属性，以及属性的支持字段。该类还有一个无参数构造函数，用于将支持字段初始化为默认值。

步骤 4：单击 Visual Studio 菜单栏上的 Project，然后选择 Add Class....。Add New Item 窗口应出现。确保将 Class 选为项目类型。将默认文件名更改为 CDAccount.cs，然后单击 Add 按钮。这会将名为 CDAccount.cs 的源代码文件添加到项目中。

步骤 5：CDAccount.cs 文件现在应在代码编辑器中显示。按以下方式完成 CDAccount 类的代码：
- 在类标题末尾键入 : SavingsAccount 以指示该类从 SavingsAccount 类派生。（参见 Program 10-4 中的第 9 行。）
- 键入 Program 10-4 中第 11–25 行所示的代码。类代码非常简单直接。它声明了一个名为 MaturityDate 的属性以及该属性的支持字段。该类还有一个无参数构造函数，用于将支持字段初始化为空字符串。

步骤 6：在代码编辑器中打开 Form1.cs 文件。键入 Program 10-5 中第 25–57 行所示的 GetCDData 方法的注释和代码。注意在第 23 行中，该方法有一个名为 account 的 CDAccount 参数。调用此方法时，我们将一个 CDAccount 对象作为参数传递给它。
GetCDData 方法的目的是读取用户在窗体文本框中输入的数据，并将该数据存储在 account 对象的属性中。对利率和余额输入的值进行验证。

步骤 7：接下来，为 Button 控件创建 Click 事件处理程序。将视图切换到设计器中的 Form1 窗体。双击 createObjectButton 控件。这将在代码编辑器中打开 Form1.cs 文件，你将看到一个名为 createObjectButton_Click 的空事件处理程序。通过键入 Program 10-5 中第 61–71 行所示的代码来完成事件处理程序。让我们来审查此代码：
第 62 行：此语句在内存中创建一个 CDAccount 对象，由名为 myAccount 的变量引用。
第 65 行：此语句调用 GetCDData 方法，将 myAccount 对象作为参数传递。方法执行后，myAccount 对象的属性将设置为用户输入的值。
第 68–71 行：这些语句显示 myAccount 对象属性的值。

步骤 8：将视图切换回设计器中的 Form1 窗体，然后双击 exitButton 控件。在代码编辑器中，你将看到一个名为 exitButton_Click 的空事件处理程序。通过键入 Program 10-5 中第 76–77 行所示的代码来完成事件处理程序。

步骤 9：保存项目。然后，在键盘上按 [key icon] 或单击工具栏上的 Start Debugging 按钮 ([play icon]) 来编译并运行应用程序。应用程序运行后，在 TextBox 控件中输入一些示例数据，然后单击 Create Object 按钮。你应该会在 Object Properties 组框中看到输入的值。图 10-8 显示了一个示例。完成后，单击 Exit 按钮。

## 图 10-8 CD Account Test 应用程序

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_638_0.png)

> **注意：** CDAccount 类中的 MaturityDate 属性实现为字符串。如果你愿意，可以使用 .NET Framework 提供的 DateTime 数据类型。本书未介绍 DateTime 数据类型，但如果你愿意探索，可以自行研究并设计一种方法，将 MaturityDate 属性实现为 DateTime 而不是字符串。

## 程序 10-3 CD Account Test 应用程序中 SavingsAccount.cs 文件的完整代码 Test application

```
1 using System;
2 using System.Collections.Generic;
3 using System.Linq;
4 using System.Text;
5 using System.Threading.Tasks;
6
7 namespace CD_Account_Test
8 {
9     class SavingsAccount
10    {
11    // Fields
12    private string _accountNumber;
13    private decimal _interestRate;
14    private decimal _balance;
15
16    // Constructor
17    public SavingsAccount()
18    {
19    _accountNumber = "";
20    _interestRate = 0;
21    _balance = 0;
22    }
23
24    // AccountNumber property
```

