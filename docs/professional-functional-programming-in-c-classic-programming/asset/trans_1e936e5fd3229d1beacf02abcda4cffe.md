

优势：当你开始使用它们时，你要么一直坚持直到获得你所期待的那种心智突破，要么就放弃它们。没有中间状态。

在C#中的函数式编程里，有大量的中间状态。事实上，中间状态往往就是关键所在。今天，C#语言和.NET平台是一个混合世界，坚持单一真理之路永远无法提供最佳结果。

你需要决定如何为每个小部分、模块和单元编写代码，并且需要反复审视你的决定以确认你做的是正确的事情。混合平台的优势在于它们给你灵活性。它们允许你选择和调整工具，以便你能尽可能做好工作。同时，这些特性也是混合平台最大的缺点。如果你没有准备好做出明智的决定，你就失去了灵活性的优势！

## 重构

程序员所处理的代码中，很大一部分已经存在。即使在.NET平台上，代码也已经编写了近十年。更重要的是，用C#语言编写的代码中很大一部分并不是真正的新代码。它们之所以是新的，是因为是从头开始用C#编写的，但遵循的是程序员在开始编写C#代码之前所使用的完全相同的想法。这些是面向对象系统的基本思想，模式范围从简单的类层次结构到企业级多层数据交换，这些思想在MFC、Java、Delphi等平台上很受欢迎。

重构——即进行结构性代码更改以促进重用和可维护性的过程——之所以是必需的，有很多原因。每个程序员都在不断地重构，这可以是一个健康的演化过程，随着时间的推移带来更好的软件质量。现代软件开发方法论（如敏捷方法）将重构作为开发周期中应使用的规定技术。“红、绿、重构”有时被称为测试驱动开发（TDD）的座右铭。

重构的核心思想是对现有代码进行更改而不改变该代码的结果。你可以从远处或近处来看待这一点，定义可能会略有不同。例如，当你重构单个方法的内容时，你旨在不改变的结果可能是该方法的返回类型和值。另一方面，你也可以重构更大的系统，在这种情况下，单个方法及其返回类型和值的网络可能会发生变化。无论你做什么，你都需要确保保持结果不变的目标得以实现，这通常涉及在许多不同级别上进行自动化测试。

本书不会再详细介绍重构的一般内容。关于该主题已有许多出版物可供参考。在C#中函数式编程思想的背景下，重要的要点如下：

- 你无论如何都会进行重构。
- 重构是一个定义明确的理念，配有相关技术，使其成为一种安全的实践。
- 重构是你开始有选择地将函数式思想应用到代码特定部分的完美载体，同时确保没有任何东西被破坏。

本章的示例解决方案包含两个独立的示例项目，演示了重构现有代码的某些方面。其中一个项目是小型业务应用用例的抽象实现，另一个是曼德勃罗分形计算算法的实现，以代表更科学的场景。两个示例都有多个阶段，分别在不同的项目中表示，以便你可以逐步跟进。

## 带Windows Forms UI的列表过滤

第一个示例的第一阶段位于名为ShowFilteredListUgly的项目中，该项目位于解决方案文件夹Show Filtered List中。运行该项目，它会弹出一个Windows Forms用户界面，在列表框中显示一个数据列表（在此例中只是名称）。窗体包含一个编辑字段，你可以在其中输入字符串来过滤列表。

为简单起见，此示例的代码完全包含在文件Form1.cs中，这是可视Form派生类的代码隐藏文件。构造函数声明下方的前几行声明了一些类级字段：

```
Person[] people;
const int maxPeople = 10;
Person[] displayPeople;
int displayCount;
```

数组用于存储源数据本身，以及当前（根据当前过滤器设置）在UI中可见的那些人员列表。为源数组中要包含的最大人数定义了一个常量值，并为当前可见的人数定义了一个变量。

接下来，InitData函数在people数组中创建一些测试数据，ResetDisplayPeople函数将displayPeople初始化为相同的基本状态：

```
private void InitData() {
    people = new Person[maxPeople];
    people[0] = new Person { Name = "Anna" };
    people[1] = new Person { Name = "Chris" };
    people[2] = new Person { Name = "Willy" };
    people[3] = new Person { Name = "Hugh" };
    people[4] = new Person { Name = "Steve" };
    people[5] = new Person { Name = "Betty" };
    people[6] = new Person { Name = "Carla" };
    people[7] = new Person { Name = "John" };
    people[8] = new Person { Name = "Pete" };
    people[9] = new Person { Name = "Susan" };
    displayPeople = new Person[maxPeople];
    ResetDisplayPeople();
}
```

```
private void ResetDisplayPeople() {
    displayCount = people.Length;
    for (int i = 0; i < displayCount; i++)
        displayPeople[i] = people[i];
}
```

下一个方法UpdateUI，通过在列表框中创建相应的项目，使displayPeople数组中的元素在UI中可见。

```csharp
private void UpdateUI() {
    DisplayListBox.Items.Clear();
    for (int i = 0; i < displayPeople.Length; i++)
        DisplayListBox.Items.Add(displayPeople[i]);
}
```

当用户单击过滤按钮时执行的逻辑在按钮单击事件的事件处理程序中实现：

```csharp
private void button1_Click(object sender, EventArgs e) {
    string filter = FilterTextBox.Text;
    if (filter != null && filter != "")
        FilterData(filter);
    else
        ResetDisplayPeople();
    UpdateUI();
}
```

最后还有一个方法实现了过滤逻辑本身：

```csharp
private void FilterData(string filter) {
    int filteredCount = 0;
    for (int i = 0; i < maxPeople; i++)
        if (people[i].Name.Contains(filter))
            displayPeople[filteredCount++] = people[i];
    displayCount = filteredCount;
}
```

这些方法中的每一个都非常简单，不需要进一步解释。

当然，这个小应用程序乍一看似乎有点奇怪，原因有几个。最引人注目的可能是使用数组进行数据存储，以及数据似乎被大量复制的事实。后者是决定不使用数据绑定的结果。

这些实现细节在.NET平台上可能让你觉得有点过时，但这并不意味着它们不常见。大多数程序员可能在某个时候都写过这样的代码，并且根据你使用的平台和语言，你今天可能会毫不犹豫地写出这样的代码。选择使用数组而不是List<T>并且不使用数据绑定的决定，是为了专注于此应用程序核心的精确算法。毕竟，数组基本上是计算机内存中某处数据块的低级表示，任何其他更高级别的API仍然需要在相同的内存中存储相同的数据。数据绑定是一个不错的API，用于自动化将数据传输到UI和从UI传输数据的过程，但归根结底，此示例中的列表框是一个Windows控件，它需要在某个时刻创建其元素，无论是否借助自动数据绑定。

此示例的真正重点应该放在业务逻辑算法上，因此也应该放在数据存储位置的选择上。业务逻辑在FilterData方法中实现。当然，检查一个字符串是否包含在另一个字符串中是最简单的

