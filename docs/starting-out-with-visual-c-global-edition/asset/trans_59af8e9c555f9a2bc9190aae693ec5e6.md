

## 将对象传递给基类参数

多态性在设计应用程序时为你提供了很大的灵活性。例如，请看下面的方法：

```
private void ShowAnimalInfo(Animal animal)
{
    MessageBox.Show("Species: " + animal.Species);
    animal.MakeSound();
}
```

此方法显示关于动物的信息。因为它有一个 Animal 变量作为其参数，所以在调用该方法时，你可以将 Animal 对象传递给该方法。然后，该方法显示该对象的 Species 属性并调用其 MakeSound 方法。

ShowAnimalInfo 方法使用 Animal 对象，但如果你也需要显示 Dog 对象和 Cat 对象的相同信息的方法怎么办？你需要为每种类型编写额外的方法吗？由于多态性，答案是否定的。除了 Animal 对象，你还可以将 Dog 对象或 Cat 对象作为参数传递给之前显示的 ShowAnimalInfo 方法。

在教程 10-2 中，你将完成一个应用程序，该应用程序使用 Animal、Dog 和 Cat 类来演示多态性。

## 教程 10-2：完成多态性应用程序

在本教程中，你将完成多态性应用程序，该应用程序演示本节中显示的 Animal、Dog 和 Cat 类。该应用程序还包含之前描述的 ShowAnimalInfo 方法。

该应用程序的窗体（已为你创建）如图 10-9 所示。当你运行完成的应用程序时，单击"创建动物"按钮会创建 Animal 类的一个对象，并将该对象传递给 ShowAnimalInfo 方法。单击"创建狗"按钮会创建 Dog 类的一个对象，并将该对象传递给 ShowAnimalInfo 方法。单击"创建猫"按钮会创建 Cat 类的一个对象，并将该对象传递给 ShowAnimalInfo 方法。

### 图 10-9 多态性应用程序的窗体

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_648_0.png)

- 1. 启动 Visual Studio。打开学生示例程序 Chap10 文件夹中名为 Polymorphism 的项目。
- 2. 单击 Visual Studio 菜单栏上的"项目"，然后选择"添加类..."。应出现"添加新项"窗口。确保"类"被选为项目类型。将默认文件名更改为 Animal.cs，然后单击"添加"项。这会将一个名为 Animal.cs 的默认代码文件添加到项目中。

步骤 3：Animal.cs 文件现在应在代码编辑器中显示。添加程序 10-6 第 6 行所示的 using 指令。这是为了让类能够调用 MessageBox.Show 方法。接下来，通过键入程序 10-6 中的第 12–32 行来完成 Animal 类的代码。

步骤 4：单击 Visual Studio 菜单栏上的"项目"，然后选择"添加类..."。应出现"添加新项"窗口。确保"类"被选为项目类型。将默认文件名更改为 Dog.cs，然后单击"添加"按钮。这会将一个名为 Dog.cs 的源代码文件添加到项目中。

步骤 5：Dog.cs 文件现在应在代码编辑器中显示。添加程序 10-7 第 6 行所示的 using 指令。这是为了让类能够调用 MessageBox.Show 方法。接下来，在程序 10-7 第 10 行所示的类头中添加 : Animal 表示法。然后，通过键入程序 10-7 中的第 12–33 行来完成 Dog 类的代码。

步骤 6：单击 Visual Studio 菜单栏上的"项目"，然后选择"添加类..."。应出现"添加新项"窗口。确保"类"被选为项目类型。将默认文件名更改为 Cat.cs，然后单击"添加"按钮。这会将一个名为 Cat.cs 的源代码文件添加到项目中。

步骤 7：Cat.cs 文件现在应在代码编辑器中显示。添加程序 10-8 第 6 行所示的 using 指令。这是为了让类能够调用 MessageBox.Show 方法。接下来，在程序 10-8 第 10 行所示的类头中添加 : Animal 表示法。然后，通过键入程序 10-8 中的第 12–33 行来完成 Cat 类的代码。

步骤 8：在代码编辑器中打开 Form1.cs 文件。键入程序 10-9 第 20–27 行所示的 ShowAnimalInfo 方法的注释和代码。

步骤 9：接下来，你为按钮控件创建 Click 事件处理程序。将视图切换到设计器中的 Form1 窗体。双击 createAnimalButton 控件。这会在代码编辑器中打开 Form1.cs 文件，你将看到一个名为 createAnimalButton_Click 的空事件处理程序。通过键入程序 10-9 中第 31–32 行所示的代码来完成事件处理程序。让我们回顾一下这段代码。第 31 行创建 Animal 类的一个对象，将"普通动物"作为参数传递给构造函数。第 32 行将该对象传递给 ShowAnimalInfo 方法。

步骤 10：将视图切换到设计器中的 Form1 窗体。双击 createDogButton 控件。这将在代码编辑器中打开 Form1.cs 文件，你将看到一个名为 createDogButton_Click 的空事件处理程序。通过键入程序 10-9 中第 37–39 行所示的代码来完成事件处理程序。让我们回顾一下这段代码。第 37 行创建 Dog 类的一个对象，将"Fido"作为参数传递给构造函数。第 38 行在消息框中显示该对象的 Name 属性。第 39 行将该对象传递给 ShowAnimalInfo 方法。

步骤 11：将视图切换到设计器中的 Form1 窗体。双击 createCatButton 控件。这会在代码编辑器中打开 Form1.cs 文件，你将看到一个名为 createCatButton_Click 的空事件处理程序。通过键入程序 10-9 中第 44–46 行所示的代码来完成事件处理程序。让我们回顾一下这段代码。第 44 行创建 Cat 类的一个对象，将"Kitty"作为参数传递给构造函数。第 45 行在消息框中显示该对象的 Name 属性。第 46 行将该对象传递给 ShowAnimalInfo 方法。

步骤 12：将视图切换回设计器中的 Form1 窗体，并双击 exitButton 控件。在代码编辑器中，你将看到一个名为 exitButton_Click 的空事件处理程序。通过键入程序 10-9 中第 51–52 行所示的代码来完成事件处理程序。

步骤 13：保存项目。然后，按键盘上的键或单击工具栏上的"开始调试"按钮()来编译并运行应用程序。当应用程序运行时，单击"创建动物"按钮。你应该在消息框中看到以下消息：
物种：普通动物
Grrrrrr
接下来，单击"创建狗"按钮。你应该在消息框中看到以下消息：
狗的名字是 Fido
物种：Dog
Woof! Woof!
接下来，单击"创建猫"按钮。你应该在消息框中看到以下消息：
猫的名字是 Kitty
物种：Cat
Meow
完成后，单击"退出"按钮。

### 程序 10-6 多态性应用程序中 Animal.cs 文件的完整代码

```
1 using System;
2 using System.Collections.Generic;
3 using System.Linq;
4 using System.Text;
5 using System.Threading.Tasks;
6
7 using System.Windows.Forms; // Needed for MessageBox
8
9 namespace Polymorphism
10 {
11     class Animal
12     {
13     // Field
14     private string _species;
15
16     // Constructor
17     public Animal(string species)
18     {
19         _species = species;
20     }
21
22     // Species property
23     public string Species
24     {
25         get { return _species; }
26         set { _species = value; }
27     }
28
29     // MakeSound method
public virtual void MakeSound()
30 {
31 MessageBox.Show("Grrrrrr");
32 }
33 }
34 }
```

### 程序 10-7 多态性应用程序中 Dog.cs 文件的完整代码

```
1 using System;
2 using System.Collections.Generic;
3 using System.Linq;
4 using System.Text;
5 using System.Threading.Tasks;
6 using System.Windows.Forms; // Needed for MessageBox
7
8 namespace Polymorphism
9 {
10 class Dog : Animal
11 {
12 // Field
13 private string _name;
14
15 // Constructor
16 public Dog(string name)
17 : base("Dog")
18 {
19 _name = name;
20 }
21
22 // Name property
23 public string Name
24 {
25 get { return _name; }
26 set { _name = value; }
27 }
28
29 // MakeSound method
30 public override void MakeSound()
31 {
32 MessageBox.Show("Woof! Woof!");
33 }
34 }
35 }
```

### 程序 10-8 多态性应用程序中 Cat.cs 文件的完整代码

```
1 using System;
2 using System.Collections.Generic;
3 using System.Linq;
4 using System.Text;
5 using System.Threading.Tasks;
6 using System.Windows.Forms; // Needed for MessageBox
7
8 namespace Polymorphism
9 {
10 class Cat : Animal
11 {
12 // Field
13 private string _name;
```

