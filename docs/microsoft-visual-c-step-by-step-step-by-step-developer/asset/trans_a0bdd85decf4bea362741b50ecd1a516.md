

4. 要实现 findByPhoneNumberClick，请输入以下粗体显示的代码：

```
private void findByPhoneNumberClick(object sender, RoutedEventArgs e)
{
    string text = phoneNumber.Text;
    if (!String.IsNullOrEmpty(text))
    {
        PhoneNumber personsPhoneNumber = new PhoneNumber(text);
        Name personsName = this.phoneBook[personsPhoneNumber];
        name.Text = String.IsNullOrEmpty(personsName.Name.Text) ?
            "Not Found" : personsName.Name.Text;
    }
}
```

此代码执行以下任务：

- 它从窗体上的 phoneNumber 框读取 Text 属性的值。这是一个包含用户键入的电话号码的字符串。
- 如果字符串不为空，它将使用索引器在 PhoneBook 对象中搜索与该电话号码对应的名称。
- 它将索引器返回的 Name 结构的 Text 属性写入窗体上的 name 框。

5. 在“生成”菜单上，选择“生成解决方案”，然后更正出现的任何错误。

## 测试应用程序

1. 在“调试”菜单上，选择“开始调试”。

2. 在相应的框中键入您的姓名和电话号码，然后展开命令栏并选择“添加”。（您可以通过选择省略号来展开命令栏。）

当您选择“添加”按钮时，Add 方法会将信息存储在电话簿中并清空框，以便它们准备好执行搜索。

3. 使用一些不同的姓名和电话号码重复步骤 2 几次，以便电话簿包含一系列条目。请注意，应用程序不会检查您输入的姓名和电话号码，您可以多次输入相同的姓名和电话号码。出于此演示的目的，为避免混淆，请确保提供不同的姓名和电话号码。

4. 将步骤 3 中使用的姓名键入“姓名”框，然后选择“按姓名查找”。

您在步骤 3 中输入的姓名的联系人所添加的电话号码将从电话簿中检索并显示在“电话号码”框中。

5. 在“电话号码”框中键入不同联系人的电话号码，然后选择“按电话号码查找”。

联系人姓名将从电话簿中检索并显示在“姓名”框中。

6. 将您未在电话簿中输入的姓名键入“姓名”框，然后选择“按姓名查找”。

这次，“电话号码”框将显示消息“未找到”。

7. 关闭窗体并返回到 Visual Studio 2022。

## 摘要

在本章中，您了解了如何使用索引器为类中的数据提供类似数组的访问。您学习了如何创建可以获取索引并通过 get 访问器定义的逻辑返回相应值的索引器，并了解了如何使用带有索引的 set 访问器在索引器中填充值。

- 如果要继续下一章，请保持 Visual Studio 2022 运行并转到第 17 章，“泛型简介”。
- 如果要立即退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果看到保存对话框，请选择“是”并保存项目。

## 快速参考

| 要 | 执行此操作 |
|---|---|
| 使用二进制或十六进制表示法指定整数值 | 使用 0b（用于二进制值）或 0x（用于十六进制值）前缀。为二进制值包含分隔符以便于阅读。例如：`int moreData = 0b_0000_1111_0000_0010_0101_1010_1100_0011; uint moreData = 0x0_F0_5A_CC_CF;` |
| 以其二进制或十六进制表示形式显示整数值 | 使用 Convert.ToString 方法，并将 2（用于二进制）或 16（用于十六进制）指定为数字基数。例如：`uint moreHexData = 0xF0_5A_CC_CF; Console.WriteLine($"Convert.ToString(moreHexData, 2)"); // displays 111100000101101011001100001111` |
| 为类或结构创建索引器 | 声明索引器的类型，后跟关键字 this，然后是方括号中的索引器参数。索引器的主体可以包含 get 和/或 set 访问器。例如：`struct RawInt { ... public bool this [ int index ] { get { ... } set { ... } } ... }` |
| 在接口中定义索引器 | 使用 get 和/或 set 关键字定义索引器。例如：`interface IRawInt { bool this [ int index ] { get; set; } }` |
| 在类或结构中实现接口索引器 | 在实现接口的类或结构中，定义索引器并实现访问器。例如：<br>`struct RawInt : IRawInt`<br>`{`<br>`    ...`<br>`    public bool this [ int index ]`<br>`    {`<br>`        get { ... }`<br>`        set { ... }`<br>`    }`<br>`    ... }` |
| 在类或结构中使用显式接口实现实现由接口定义的索引器 | 在实现接口的类或结构中，指定接口但不指定索引器可访问性。例如：<br>`struct RawInt : IRawInt`<br>`{`<br>`    ...`<br>`    bool IRawInt.this [ int index ]`<br>`    {`<br>`        get { ... }`<br>`        set { ... }`<br>`    }`<br>`    ... }` |

## 泛型简介

完成本章后，您将能够：

- 解释泛型的目的。
- 使用泛型定义类型安全的类，并根据指定为类型参数的类型创建泛型类的实例。
- 定义实现与其操作的数据类型无关的算法的泛型方法。
- 创建并实现泛型接口。

第 8 章，“了解值和引用”，向您展示了如何使用 object 类型引用任何类的实例。您可以使用 object 类型存储任何类型的值，并且在需要将任何类型的值传递给方法时，可以使用 object 类型定义参数。方法还可以通过将 object 指定为返回类型来返回任何类型的值。虽然此做法非常灵活，但它让程序员负责记住实际使用的是什么类型的数据。如果程序员犯错，这可能导致运行时错误。在本章中，您将了解泛型，这是一项旨在帮助您防止此类错误的功能。

## 问题：object 类型的问题

要了解泛型，值得详细查看它们旨在解决的问题。

假设您需要建模先进先出结构（例如队列）。您可以创建如下类：

```
class Queue
{
    private const int DEFAULTQUEUESIZE = 100;
    private int[] data;
    private int head = 0, tail = 0;
    private int numElements = 0;

    public Queue()
    {
        this.data = new int[DEFAULTQUEUESIZE];
    }

    public Queue(int size)
    {
        if (size > 0)
        {
            this.data = new int[size];
        }
        else
        {
            throw new ArgumentOutOfRangeException("size", "Must be greater than zero");
        }
    }

    public void Enqueue(int item)
    {
        if (this.numElements == this.data.Length)
        {
            throw new Exception("Queue full");
        }
        this.data[this.head] = item;
        this.head++;
        this.head %= this.data.Length;
        this.numElements++;
    }

    public int Dequeue()
    {
        if (this.numElements == 0)
        {
            throw new Exception("Queue empty");
        }
        int queueItem = this.data[this.tail];
        this.tail++;
        this.tail %= this.data.Length;
        this.numElements--;
        return queueItem;
    }
}
```

此类使用数组为保存数据提供循环缓冲区。此数组的大小由构造函数指定。应用程序使用 Enqueue 方法将项添加到队列，并使用 Dequeue 方法从队列中提取项。私有 head 和 tail 字段跟踪向数组中插入项的位置以及从数组中检索项的位置。numElements 字段指示数组中有多少项。Enqueue 和 Dequeue 方法使用这些字段来确定存储或检索项的位置，并执行一些基本的错误检查。

应用程序可以创建 Queue 对象并调用这些方法，如以下代码示例所示。请注意，出队项的顺序与入队项的顺序相同：

```
Queue queue = new Queue(); // Create a new Queue
queue.Enqueue(100);
queue.Enqueue(-25);
queue.Enqueue(33);
Console.WriteLine($"{queue.Dequeue()}"); // Displays 100
Console.WriteLine($"{queue.Dequeue()}"); // Displays -25
Console.WriteLine($"{queue.Dequeue()}"); // Displays 33
```

