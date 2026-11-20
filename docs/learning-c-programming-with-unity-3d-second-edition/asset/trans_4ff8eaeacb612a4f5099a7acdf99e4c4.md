

当 Physics.Raycast() 更新时，transform 原始体的位置会被赋值为 hit.point。这会在每一帧发生；此时运行游戏，我们会看到 transform 原始体在 Game 视图中随鼠标移动，表现得像鼠标下方的光标。

![](img/c2d973d966e3bd0374c67db0671bafd0_138_0.png)

游戏通常不会让角色在场景中移动得像移动鼠标那样快。但世界位置很重要。如果我们想让角色移动到光标位置，就需要知道鼠标在世界中指向的位置。

## 4.3.2 移动到点

Unity 场景“第 4.3.2 节”与前一节的设置相同，只是附加了一个带有 MoveToPoint.cs 脚本的小角色。这将让小机器人指向 transform 原始体所在的世界位置。当我们单击鼠标左键时，机器人将移动到 transform 原始体的位置。

首先，我们需要一个 Vector3，表示需要让机器人指向的方向。这是通过用 transform 原始体的位置减去机器人的位置来完成的。

```
Vector3 lookTarget = myTransformObject.transform.position - transform.position;
```

有了这个 Vector3，我们需要获取一个旋转值。Unity 中的旋转存储为 Quaternion，这是一种存储方向角度的数学类型。四元数可能比较棘手，但 Unity 的工程师为我们提供了一种使用 Quaternion.LookRotation() 计算正确四元数值的方法。这是使用看向目标的位置和机器人的向上角度来计算的。向上方向来自 transform.up，因此我们知道围绕哪个轴旋转机器人，而 lookTarget 则给出了旋转到的方向。

要使用方向值，我们想用 Quaternion.Slerp() 来旋转机器人，它的意思是平滑线性插值。插值意味着我们将使用时间，以小数值从一个值（即机器人的 transform.rotation）逐步过渡到目标旋转，在这里就是我们从 LookRotation() 函数得到的方向。

```
Quaternion direction = Quaternion.LookRotation(lookTarget, transform.up);
transform.rotation = Quaternion.Slerp(transform.rotation, direction, Time.deltaTime * 5f);
```

由于此代码位于 Update() 函数中，此旋转会在每一帧更新。现在我们将使用 Input.GetMouseButton(0) 来判断鼠标左键是否被按下。GetMouseButton(1) 则对应鼠标右键。我们将使用 if() 语句来更新名为 moveToPosition 的移动目标。

当鼠标左键按下时，我们将 moveToPosition 的值设置为 transform 原始体的位置，即 myTransformObject.transform.position，如代码所示。

```
if (Input.GetMouseButton(0))
{
    moveToPosition = myTransformObject.transform.position;
}
```

只要鼠标左键保持按下，此值就会持续更新。为了让机器人实际移动到该位置，我们将把机器人的 `transform.position` 赋值为另一个插值位置的结果，使用 `Vector3.Lerp()`，其中当前位置和目标位置作为值。

现在运行游戏时，我们会得到一个机器人，它会面向世界中鼠标的位置，并且只要鼠标左键被按下就会移动到那里。

![](img/c2d973d966e3bd0374c67db0671bafd0_139_0.png)

这可以视为角色在场景中移动的一个非常简单的导航系统。这将作为我们的起点。随着我们接触新系统，将能够更多地了解刚才使用的函数，并添加新系统，使机器人能够在更复杂的环境中导航。

## 4.3.3 我们学到了什么

我们才刚刚起步。我们通往僵尸毁灭之路需要大量的实践和学习。我们即将接触的一些内容可能看起来有点平凡，但这仅仅是开始。

我们正在学习一门带有新词汇和新概念的语言。借助 Unity 3D，我们将拥有一个基础，几乎可以用它来构建任何游戏。坚持下去，你很快就会写出大量代码。

直接输入实验的目的是发现数据是如何呈现给你的。同样，移动设备上的触摸和陀螺仪等系统可能会以意外的格式呈现数据。你不一定能改变数据的给定方式，但可以改变使用数据的方式。

## 4.4 类构造

作为新的 Unity C# 工程师，类对象是关注的重点。在上一章中，我们看到了 `MousePoint` 和 `MoveToPoint` 类，但这些类是如何创建的？作为 Unity 3D 工程师，所有工作都投入到构建类的内容中。这在第 3.8 节中提到过，但我们没有查看编写新类所涉及的内容。要查看类创建的实际操作，请查看 `ClassConstruction_Scene` 以及场景中同名对象上的 ClassConstruction 脚本。

为了理解什么是类，我们将在一个类内部编写一个类声明。这被称为嵌套类。编写类时，你从 `class declaration` 开始。

```
/*
 * A nested class can appear down below this comment.
 *
 *       keyword   Identifier
 *       |         |
 *       |         |
 *       v         v
 * class MyNewClass
 * {
 * }
 *
 *       separators
 *
 * Don't forget the { and } separators following the class declaration.
 */
```

ClassConstruction.cs 是从哪里来的？当你让 Unity 为你创建 C# 脚本时，Unity 3D 编辑器会为你完成大部分工作。或者，你也可以让 Visual Studio 为你创建脚本。

![](img/c2d973d966e3bd0374c67db0671bafd0_140_0.png)

解决方案资源管理器中 Assembly-CSharp 项目的右键弹出菜单将显示一个菜单，供你选择“添加->类...”项。这将打开以下对话框：

![](img/c2d973d966e3bd0374c67db0671bafd0_140_1.png)

在这里，你可以选择新的 CSharp MonoBehaviour 或 Editor 脚本来构建新脚本。默认情况下，文件名为 NewBehaviourScript.cs。在这里，Unity 3D 编写了一些指令，声明了一个名为 NewBehaviourScript 的类，然后添加了一些基础函数以供入门。我们将经历相同的步骤，以了解文件为何如此编写。我们将从类声明开始。将 NewBehaviourScript 与 ClassConstruction 脚本进行比较，看看它们有什么不同。

```
Debug.Log(dataOne.myNumber);
// 1
Debug.Log(dataTwo.myNumber);
// 7
Debug.Log(dataThree.myNumber);
// 11
```

### 4.4.1 类声明

“类声明”会发出声明，告知 Unity 3D 你的对象存在。在前面的示例中，我们使用关键字 class 后跟标识符 MyNewClass 来声明 MyNewClass 对象。合起来，class MyNewClass{} 向整个项目声明存在一个名为 MyNewClass 的对象。此声明还意味着 MyNewClass 作为标识符是特殊的，如果你为另一个对象重复使用该名称，将会创建一个错误。

```
class MyNewClass
{
}
```

类是可以包含更多对象（称为成员或类成员）的对象。通常，属性、字段、属性和组件等词语也可用于描述类的成员。在所有情况下，类的每个成员都会被赋予标识符。当你向手机添加联系人时，你会在空框中添加姓名、号码和电子邮件地址；程序员通常将这些称为字段。它们是计算机内存中的开放空间，用于存放数据。包含逻辑和代码语句的类部分称为函数成员。这些也通过其标识符访问。根据函数对类的作用，它可以分类为方法、构造函数、析构函数、索引器、运算符、属性或事件。这些函数之间的差异将在第 4.7.1.1 节、5.4.3 节、7.5 节、7.13 节和 7.15 节中讨论。类出于各种原因需要相互通信。僵尸需要知道人类在哪里，子弹需要从僵尸身上取下几块。假设一个僵尸在被消灭前还剩下几块，而人类在世界中有一个僵尸需要追赶的位置；这些信息需要共享。信息的可用性称为可访问性。数据和函数成员可以使用 public 关键字相互访问。我们稍后将观察这如何工作。在继承自 MonoBehaviour 的类中，将变量设为 public 会使标识符在编辑器的 Inspector 面板中可见。继承是在第 5.3 节中介绍的内容，在此之前还有些内容需要讲解。但是，重要的是要知道可访问性对类之间的交互有各种影响。

### 4.4.1.1 基本示例

考虑 MyNewClass() 所示的类声明。这是 ClassConstruction 类内部的一个嵌套类。嵌套类封装了声明在其父类内特定目的的目的。Zombie 和 Player 类可能拥有独立的嵌套库存类。这将允许每个中的库存以不同方式行为。

