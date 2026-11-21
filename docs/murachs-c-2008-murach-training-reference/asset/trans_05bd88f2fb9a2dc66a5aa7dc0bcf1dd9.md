

## Type 类

| 属性 | 说明 |
|------|------|
| Name | 返回包含类型名称的字符串。 |
| FullName | 返回包含类型完全限定名称的字符串，其中包括命名空间名称和类型名称。 |
| BaseType | 返回一个 Type 对象，表示类型所继承的类。 |
| Namespace | 返回包含包含类型的命名空间名称的字符串。 |

| 方法 | 说明 |
|------|------|
| GetType(fullname) | 一个静态方法，返回指定名称的 Type 对象。 |

### 使用 Type 类获取对象信息的代码

```
Object^ abc = "abc";
Type^ t = abc->GetType();
String^ message = "";
message += "Name: " + t->Name + "\n";
message += "Namespace: " + t->Namespace + "\n";
message += "FullName: " + t->FullName + "\n";
message += "BaseType: " + t->BaseType->Name + "\n";
MessageBox::Show(message, "Type Information");
```

### 生成的对话框

![](img/d01353d46586237b3644ce924377c2d1_440_0.png)

### 如何测试对象的类型

```
if (abc->GetType()->Name == "String")
```

### 测试对象类型的另一种方法

```
if (abc->GetType() == Type::GetType("System.String"))
```

### 说明

- 每个对象都有一个 GetType 方法，该方法返回与对象类型对应的 Type 对象。
- 可以使用 Type 类的属性来获取任何对象类型的信息，例如类型名称及其基类名称。
- 上面显示的属性和方法只是 Type 类 90 多个属性和方法中的一部分。
- 可以使用静态 GetType 方法获取任何类的 Type 对象。当你想要检查对象是否为特定类型时，这很有用。

图 14-15 如何使用 Type 类获取对象类型的信息

## 如何在继承中使用强制类型转换

使用继承时另一个可能令人困惑的方面是知道何时显式强制转换继承的对象。基本规则是 C++ 可以隐式将派生类强制转换为其基类，但如果你想将基类对象视为其派生类之一，则必须使用显式强制转换。图 14-16 说明了此过程的工作原理。

此图顶部的两个方法都调用 GetDisplayText 方法以获取可显示格式的数据。第一个名为 DisplayProduct 的方法接受 Product 对象并执行 Product 类的 GetDisplayText 方法，因此它可以与 Book 或 Software 对象一起使用。相比之下，第二个名为 DisplayBook 的方法接受 Book 对象并调用 Book 类的 GetDisplayText 方法，因此它只能与 Book 对象一起使用。

第二个示例显示了不需要强制转换的代码。这里，第一条语句创建一个新的 Book 对象并将其分配给类型为 Book 的变量。然后，调用 DisplayProduct 方法来格式化该变量引用的 Book 对象。虽然 DisplayProduct 方法期望一个 Product 对象，但它可以将 Book 对象强制转换为 Product 对象，因为 Book 类派生自 Product 类。

第三个示例类似，但它将新的 Book 对象分配给类型为 Product 的变量。然后，它调用 DisplayBook 方法。但是，由于此方法期望一个 Book 对象，因此必须将 Product 对象显式强制转换为 Book 对象。如果不这样做，C++ 编译器将显示编译器错误，指示它无法将 Product 对象转换为 Book 对象。

第四个示例显示会导致强制转换异常的代码。这里，将一个 Software 对象分配给类型为 Product 的变量。然后，调用 DisplayBook 方法来格式化该变量引用的对象。请注意，此变量被显式强制转换为 Book 对象，因为这是 DisplayBook 方法所期望的。但是，由于 p 变量持有的是 Software 对象而不是 Book 对象，因此此强制转换会导致强制转换异常。

### 显示产品信息的两个方法

```
public: void DisplayProduct(Product^ p)
{
    MessageBox::Show(p->GetDisplayText("\t"));
}

public: void DisplayBook(Book^ b)
{
    MessageBox::Show(b->GetDisplayText("\t"));
}
```

### 不需要强制转换的代码

```
Book^ b = gcnew Book("C#08", "Murach's C# 2008", "Joel Murach", 54.50);
DisplayProduct(b); // Casting is not required because Book
                     // is derived from Product.
```

### 需要强制转换的代码

```
Product^ p = gcnew Book("C#08", "Murach's C# 2008", "Joel Murach", 54.50);
DisplayBook((Book^)p); // Casting is required because DisplayBook
                         // expects a Book object.
```

### 抛出强制转换异常的代码

```
Product^ p = gcnew Software("NPTN", ".NET Programmer's Toolkit",
                              "2.5", 149.50);
DisplayBook((Book^)p); // Will throw a casting exception because p is a
                         // Software object, not a Book object.
```

### 说明

- C++ 可以隐式将派生类强制转换为其基类。因此，每当需要引用其基类时，都可以使用派生类。例如，每当期望 Product 对象时，都可以指定 Book 对象，因为 Book 是 Product 的派生类。
- 当需要引用其派生类之一时，必须显式强制转换基类对象。例如，如果期望 Book 对象，则必须将 Product 对象显式强制转换为 Book。
- 如果尝试将基类对象强制转换为派生类，且该对象不是正确类型，则会抛出 InvalidCastException。例如，如果将 Software 对象存储在类型为 Product 的变量中，然后尝试将 Product 变量强制转换为 Book，则会抛出强制转换异常。

## 如何使用抽象类和密封类

本章的最后两个主题展示了如何通过使用抽象类和密封类来要求或限制在创建的类中使用继承。

### 如何使用抽象类

抽象类是不能实例化的类。换句话说，它只能用作其他类可以继承的基类。图 14-17 展示了如何使用抽象类。

要声明抽象类，请在类声明中包含 abstract 关键字，如本图顶部的 Product 类所示。然后，可以在此类中编写任何所需的成员。此外，可以编写抽象方法和抽象属性。例如，此处显示的 Product 类包含一个名为 GetDisplayText 的抽象方法。如你所见，此方法的声明包含 virtual 和 abstract 关键字，且未编写方法体。使用类似的技术编写抽象属性，如第二个示例所示。

在抽象类中包含抽象属性和方法时，必须在继承抽象类的任何类中重写它们。本图中的第三个示例说明了这一点。这里，你可以看到名为 Book 的类继承了 Product 类并重写了该类定义的抽象 GetDisplayText 方法。

此时，你可能会想为什么要使用抽象类。为了帮助你理解，请考虑本章中介绍的产品维护应用程序。该应用程序使用两种类型的产品对象：Book 对象和 Software 对象。但是，没有什么能阻止你创建 Product 类的实例。因此，Product 类层次结构实际上允许三种类型的对象：Book 对象、Software 对象和 Product 对象。

如果这不是你想要的，可以将 Product 类声明为抽象类。然后，你无法创建 Product 类本身的实例。相反，Product 类只能用作其他类的基类。

请注意，这并不意味着你不能声明抽象类型的变量。它只是意味着你不能将 gcnew 关键字与抽象类型一起用于创建该类型的实例。例如，如果将 Product 类声明为抽象类，你仍然可以声明一个可容纳 Book 或 Software 对象的 Product 变量，如下所示：

```
Product^ p = gcnew Book("C#08", "Murach's C# 2008", "Joel Murach", 54.50);
```

但是，你无法将 gcnew 关键字与 Product 类一起用于创建 Product 对象。

