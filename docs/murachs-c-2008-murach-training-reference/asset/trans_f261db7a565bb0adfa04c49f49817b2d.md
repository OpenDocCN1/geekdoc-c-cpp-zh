

## 继承的工作原理

![](img/d01353d46586237b3644ce924377c2d1_414_0.png)

## 描述

- 继承允许你基于现有类创建新类。然后，新类继承现有类的属性、方法和其他成员。
- 从现有类继承的类称为派生类、子类或子类。另一个类继承的类称为基类、父类或超类。
- 派生类可以通过向基类添加新属性、方法或其他成员来扩展基类。它还可以用自己的成员版本替换基类中的成员。具体取决于如何实现，这称为隐藏或重写。
- 在 C++ 中创建新窗体时，该窗体继承名为 System::Windows::Forms::Form 的 .NET Framework 类。因此，所有 C++ 窗体都继承此基类定义的成员。然后，当你向窗体添加控件和代码时，通过创建新属性和方法来扩展基类。

## .NET Framework 如何使用继承

图 14-2 显示，继承在 .NET Framework 中被广泛使用。此图显示了 System::Windows::Forms 命名空间中多个 Windows 窗体控件类所使用的继承层次结构的一部分。

Control 类提供所有 Windows 窗体控件共有的功能。例如，Control 类提供 Visible 和 Enabled 等属性，用于指示控件是否可见和启用，提供 Text 属性以指定与控件关联的文本，以及指定控件显示位置的属性。Control 类还提供 Focus 方法，可让你将焦点移至控件。由于这些功能由 Control 类提供，因此所有 Windows 窗体控件均可使用。

此图中的阴影类是本书迄今为止介绍的九个窗体控件类。请注意，所有这些类都直接或间接从 Control 类派生。例如，GroupBox 和 Label 控件直接继承 Control 类。但是，其他控件继承的是从 Control 类派生的类。

例如，Button、CheckBox 和 RadioButton 类都继承 ButtonBase 类。此类提供所有类型按钮控件共有的功能。例如，此类的 Image 属性可让你在按钮控件上显示图像。

同样，组合框和列表框具有由 ListControl 类提供的共有功能。其中最重要的是 Items 属性（用于访问控件显示的列表）以及 SelectedIndex、SelectedValue 和 SelectedItem 属性（用于访问列表中选定的项）。

同样，TextBoxBase 类提供文本框控件共有的一些功能。其中包括 MultiLine 属性（可让你显示多行）和 ReadOnly 属性（可让你创建只读文本框）。顺便说一句，如果你想知道为什么在 TextBox 层次结构中使用中间 TextBoxBase 类，那是因为 .NET Framework 提供了第二种文本框（称为 RichTextBox），它也继承 TextBoxBase。但是，由于本书未介绍 RichTextBox 控件，因此我未将其包含在此图中。

你可能会惊讶地发现，Form 类本身也通过另外两个类（ContainerControl 和 ScrollableControl）从 Control 类派生。窗体包含其他控件的功能由 ContainerControl 类提供。如果窗体的控件无法一次全部显示，窗体显示滚动条的功能由 ScrollableControl 类提供。

不要被此图中呈现的大量细节所困扰。事实上，System::Windows::Forms 命名空间中类的实际继承层次结构比这里所示的要复杂得多。此图的意图仅是说明，继承是 .NET Framework 内广泛使用的功能。

## 窗体控件类的继承层次结构

![](img/d01353d46586237b3644ce924377c2d1_416_0.png)

## 描述

- .NET Framework 在其自身的类中广泛使用继承。例如，继承贯穿于 System::Windows::Forms 命名空间。
- 所有控件类都从基类 Control 类派生。此类提供所有控件共有的属性和方法，例如 Tag 和 Text。与所有类一样，Control 类最终派生自 System::Object。
- 某些控件有额外的继承层。例如，ListControl 类提供 ListBox 和 ComboBox 控件共有的功能，例如 SelectedValue 属性。
- 类的完全限定名包括类所属命名空间的名称。例如，ComboBox 控件的完全限定名是 System::Windows::Forms::ComboBox。

## 从 System::Object 类继承的方法

每个类都隐式继承 System::Object 类。换句话说，System::Object 类是每个类（包括用户定义的类）的基类。这意味着，所有类都继承为 System::Object 类定义的方法。这些方法在图 14-3 中汇总。我将在本章后面介绍 GetType 方法，并现在介绍其他每个方法。

虽然 System::Object 类的方法可供每个类使用，但派生类可以提供这些方法中一个或多个方法的自己的实现。因此，这些方法在不同类中可能工作方式不同。

例如，ToString 方法的默认实现返回对象类型的完全限定名。由于这不太有用，通常会重写 ToString 方法以提供更有用的字符串表示形式。例如，Customer 类可能会重写 ToString 方法，使其返回客户的姓名。

Equals 和 GetHashCode 方法通常用于提供一种使用值而非实例引用来比较对象的方法。另请注意，Object 类具有一个静态 ReferenceEquals 方法，它提供与静态 Equals 方法相同的功能。ReferenceEquals 方法可让你测试两个对象的引用相等性，即使类重写了 Equals 方法。

C++ 使用一种称为垃圾回收的机制来自动管理内存。当垃圾回收器确定系统内存不足且系统处于空闲状态时，它会释放不再有任何引用的对象的内存。但是，在这样做之前，它会为每个此类对象调用 Finalize 方法，尽管此方法的默认实现不执行任何操作。虽然你可以重写 Finalize 方法为对象提供特定的终结代码，但很少需要这样做。

此图中显示的最后一个方法是 MemberwiseClone。你可以使用此方法创建对象的简单副本，该副本不将其他对象作为属性或字段公开。你将在下一章中了解有关克隆对象的更多信息。

## System::Object 类的方法

| 方法 | 描述 |
| :--- | :--- |
| `ToString()` | 返回包含对象类型完全限定名的字符串。 |
| `Equals(object)` | 如果此对象引用与指定对象相同的实例，则返回 true。否则，返回 false，即使两个对象包含相同的数据。 |
| `Equals(object1, object2)` | Equals 方法的静态版本，用于比较两个对象以确定它们是否引用相同的实例。 |
| `ReferenceEquals(object1, object2)` | 一个静态方法，用于确定两个对象引用是否引用相同的实例。此方法通常不被重写，因此可以用于在重写 Equals 方法的类中测试实例相等性。 |
| `GetType()` | 返回表示对象类型的 Type 对象。 |
| `GetHashCode()` | 返回对象的整数哈希代码。 |
| `Finalize()` | 释放对象使用的资源。当垃圾回收器确定不再有对象的引用时，会调用此方法。 |
| `MemberwiseClone()` | 创建对象的浅拷贝。有关详细信息，请参阅第 15 章。 |

## 描述

- System::Object 是所有类的根基类。换句话说，每个类都继承 System::Object 或某个最终继承 System::Object 的其他类。因此，System::Object 定义的方法可供所有类使用。
- 创建类时，重写 ToString 和 Equals 方法是一种常见做法，以便它们针对每个类正常工作。例如，ToString 方法可能返回唯一标识对象的值。而 Equals 方法可能比较两个对象以查看它们的值是否相等。
- 对象的哈希代码是唯一标识对象的整数。给定相同的数据，对象的每个实例都应返回相同的哈希代码。实现 GetHashCode 方法的常见方法是返回 String()->GetHashCode()。这将返回对象 ToString() 结果的哈希代码。
- 通常，你不需要为对象重写 Finalize 方法，即使其默认实现不执行任何操作。这是因为 .NET 垃圾回收器会在需要时自动回收对象的内存。但是，在这样做之前，它会调用对象的 Finalize 方法。

