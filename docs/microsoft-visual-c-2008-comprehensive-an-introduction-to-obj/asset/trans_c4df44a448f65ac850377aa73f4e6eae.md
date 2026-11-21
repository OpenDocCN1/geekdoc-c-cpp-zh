

![](img/eb7f478c8faf5839c481ed4df6f56c8b_881_0.png)

> **注释**
> 在本章末尾的“练习”部分中，你将编写一个应用程序，其中第一个学生不需要拥有最低的 ID 编号。该应用程序比此示例更实用。为了帮助你更轻松地跟随本示例，本示例假设输入的第一个学生应始终保持列表中的第一位。

现在假设你想向列表中添加第三个 Student。本示例假设第一个 Student 具有最低的 ID 编号，但第三个 Student 的 ID 编号可能介于前两个之间，或位于第二个 Student 的 ID 之后。因此，添加第三个 Student 的步骤如下：

- 1. 为新的第三个 Student 分配内存。
- 2. 获取新 Student 的数据。
- 3. 如果新的第三个 Student 的 ID 编号大于第一个 Student 的 ID 编号但小于第二个 Student 的 ID 编号，则将第一个 Student 的 nextStudent 值设置为指向第三个 Student，并将新的第三个 Student 的 nextStudent 值设置为指向第二个 Student。例如，如果列表中已有 Students 101 和 108，而你添加 104，则过程如图 19-6 所示。必须设置第一个 Student 的 nextStudent 值和新 Student 的 nextStudent 值（见图中的阴影部分），但添加的第二个 Student 保持不变。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_881_1.png)

- 4. 如果新的第三个 Student 的 ID 编号大于第一个和第二个 Student 的 ID 编号，则将第二个 Student 的 nextStudent 值设置为指向新的第三个 Student，并将新的第三个 Student 的 nextStudent 值设置为 null。例如，如果新 Student 的 ID 编号为 110，则过程如图 19-7 所示。必须更改添加的第二个 Student 的 nextStudent 值，但列表中第一个 Student 保持不变。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_882_0.png)

随着更多 Student 被输入列表，必须进行更多比较，但过程实际上并不更复杂。对于要添加的每个新 Student，请执行以下步骤：

- 1. 为新 Student 分配内存。
- 2. 获取新 Student 的数据。
- 3. 声明一个名为 current 的变量，并在此处保存对第一个 Student 的引用。
- 4. 当新 Student 的 ID 编号大于当前 Student 的 ID 编号时，将当前 Student 的引用保存在名为 previous 的变量中，然后更改 current 使其保存 current 的 nextStudent 值，然后再次检查。
- 5. 当新 Student 的 ID 编号不大于当前 Student 的 ID 编号时，意味着新 Student 位于 previous Student 和 current Student 之间。因此，将 previous Student 的 nextStudent 值设置为新 Student，并将新 Student 的 nextStudent 值设置为当前 Student。

图 19-8 展示了将新 Student 添加到链表的程序代码。第一个阴影部分提供了将 Student 放置在列表中正确位置的逻辑。第一个阴影部分的逻辑可以总结如下：

- » 当未到达列表末尾，且新 Student 的 ID 编号大于当前 Student 的编号时，将当前 Student 保存在 previous 中，并使当前 Student 变为下一个 Student。当阴影循环结束时，新 Student 的正确位置已知——它位于 previous 和 current 之间。

在找到正确位置后，代码第二个阴影部分的逻辑可以用一句话总结：

- » 将新 Student 的 nextStudent 值设置为指向 previous Student 曾经指向的位置，并将 previous Student 的 nextStudent 值设置为指向新 Student。

```
using System;
public class AddStudentsToLinkedList
{
    public static void Main()
    {
        Student firstStudent = new Student();
        firstStudent = EnterStudentData(101);
        firstStudent.NextStudent = null;
        const int QUIT = 999;
        int newId;
        Student previous = null;
        Student current;
        Console.Write("Enter student ID number or (0) to quit ", QUIT);
        newId = Convert.ToInt32(Console.ReadLine());
        while(newId != QUIT)
        {
            current = firstStudent;
            while(current != null && newId > current.IdNumber)
            {
                previous = current;
                current = current.NextStudent;
            }
            Student newStudent = new Student();
            newStudent = EnterStudentData(newId);
            newStudent.NextStudent = previous.NextStudent;
            previous.NextStudent = newStudent;
            DisplayList(firstStudent);
            Console.Write("Enter student ID number or (0) to quit ",
            QUIT);
            newId = Convert.ToInt32(Console.ReadLine());
        }
    }
}

public static Student EnterStudentData(int newId)
{
    Student temp = new Student();
    temp.IDNumber = newId;
    Console.Write("Enter name for Student {0} ", newId);
    temp.Name = Console.ReadLine();
    Console.Write("Enter phone number ");
    temp.PhoneNumber = Console.ReadLine();
    return temp;
}

public static void DisplayList(Student current)
{
    while(current != null)
    {
        Console.WriteLine(current.ToString());
        current = current.NextStudent;
    }
}
```

图 19-8（续）

图 19-9 展示了程序的典型执行情况。在提示用户输入 Student 101 的数据后，用户将不断被提示输入更多 Student。每个新 Student 都会被插入到列表的正确位置，并显示现有列表。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_884_0.png)

图 19-9 AddStudentsToLinkedList 应用程序的典型执行情况

> 注释
> 为了保持此示例的简单性，用户输入第一个学生 ID 编号，该编号始终保持最低 ID 编号。对于专业应用程序，你可以允许用户按任意顺序输入数据（如你将在本章末尾的“练习”部分中所做），或为潜在错误添加异常处理代码。

## 更复杂的链表

前一节讨论的链表是一个 **单向链表**。列表以对第一个节点的引用开始，每个节点包含对单个下一个节点的引用。当节点的链接为 `null` 时，列表结束。

> **更多**
> 
> C# 包含一个名为 `LinkedList<>` 的类，为你提供可用的链表功能。要理解此类，你必须先了解泛型类，将在下一章中介绍。

你还可以创建一个 **循环单向链表**，其中最后一个节点保存对第一个节点的引用，如图 19-10 的图所示。此列表提供一个闭合圆圈。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_885_0.png)

> **更多**
> 
> 链表由 Allen Newell、Cliff Shaw 和 Herbert Simon 于 1955 年和 1956 年在 RAND 公司开发。它们是信息处理语言 (IPL) 的主要数据结构，IPL 已用于早期人工智能程序，例如逻辑理论机、通用问题求解器和一个国际象棋程序。

你可以将类元素设计为 **双向链表** 的一部分。在 **双向链表** 中，每个节点包含两个引用：一个指向下一个元素，一个指向前一个元素。使用双向链表，你可以向两个方向查找对象。例如，在搜索 ID 编号相对较高的 `Student` 时，最好从列表末尾开始搜索并向后遍历。图 19-11 显示了双向链表在内存中的样子。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_885_1.png)

你还可以创建一个 **循环双向链表**，其中第一个节点的 previous 引用指向列表中的最后一个对象，最后一个节点的 next 引用指向列表中的第一个对象。

## 使用链表

将对象放入链表后，你可能希望将它们存储在数据文件中，或者可能希望搜索列表以查找特定对象。但是，单独的链表用途有限。它们的主要用途是帮助你更好地理解另外两种结构：栈和队列。

- **T T F**

- **两个真相和一个谎言：创建和使用链表**

- 1. 链表中的每个对象都是一个节点；你通常继续遍历链表对象，直到属于最后一个节点的链接为 `null`。
- 2. 通常，当你将新对象插入链表时，所需的唯一操作是重新分配单个引用。
- 3. 链表可以是单向链表或双向链表，也可能是循环链表。

- *谎言是陈述 #2。通常，当你将新对象插入链表时，所需的唯一操作是重新分配两个引用。*

