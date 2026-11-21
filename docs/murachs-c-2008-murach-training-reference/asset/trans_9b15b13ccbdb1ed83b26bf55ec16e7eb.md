

## 字段声明示例

```
private: int quantity;       // A private field
public: double Price;      // A public field
```

## 使用公共字段而非属性的 Product 类版本

```
using namespace System;
public ref class Product
{
    // Public fields
    public: String^ Code;
    public: String^ Description;
    public: double Price;
    public: Product(void)
    {
    }
    public: Product(String^ code, String^ description, double price)
    {
        this->Code = code;
        this->Description = description;
        this->Price = price;
    }
    public: String^ GetDisplayText(String^ sep)
    {
        return Code + sep + Price.ToString("c") + sep + Description;
    }
};
```

## 描述

- 在类级别内定义的变量称为字段。
- 字段可以是原始数据类型、.NET Framework 中的类或用户定义的类。
- 可以使用 private 访问说明符来防止其他类访问字段。然后，该字段只能从类内部访问。
- 实例变量是在类中定义并在对象实例化时分配的字段。每个对象实例都有每个实例变量的单独副本。
- 公共字段是使用 public 访问说明符声明的字段。公共字段可以被应用程序中的其他类访问，很像属性。但是，属性可以具有附加功能，使其比公共字段更有用。

## 如何编写属性

图 12-7 展示了编写属性的语法。如您所见，属性声明同时指定属性的类型和名称。此外，属性通常使用 public 访问说明符声明，以便其他类可以访问它。

在定义属性的块中，可以包含两个称为访问器的块，因为它们提供对属性值的访问。当请求检索属性值时，会执行 get 访问器；当请求设置属性值时，会执行 set 访问器。如果同时包含 get 和 set 访问器，则该属性称为读写属性。如果只包含 get 访问器，则该属性称为只读属性。您也可以创建只写属性，它只有 set 访问器，但这很少见。

在大多数情况下，每个属性都有一个对应的私有实例变量来保存属性的值。在这种情况下，属性应与实例变量声明为相同的数据类型。通常，属性和实例变量使用相同的名称，但实例变量名称使用 camel 表示法（第一个单词以小写字符开头，之后的所有单词以大写字符开头），而属性名称使用 Pascal 表示法（每个单词以大写字符开头）。例如，Code 属性的实例变量名为 code。而名为 UnitPrice 的属性将有一个名为 unitPrice 的对应实例变量。

因为 get 访问器返回属性的值，所以它通常以 return 语句结束以提供该值。例如，在本图中的第一个属性中，return 语句只是返回保存属性值的实例变量的值。然而，第二个属性说明 get 访问器可能比这更复杂。在这里，get 访问器执行计算以确定返回的值。

set 访问器使用名为 value 的参数来指定要分配给属性的值。通常，set 访问器只是将此值分配给存储属性值的实例变量。但是，如果有必要，set 访问器可以执行更复杂的处理。例如，它可以执行数据验证。

## 编写公共属性的语法

```
public: property type PropertyName
{
    [type get() { get accessor code }]
    [void set(type value) { set accessor code }]
}
```

### 读写属性

```
public: property String^ Code
{
    String^ get()
    {
        return code;
    }
    void set(String^ value)
    {
        code = value;
    }
}
```

### 只读属性

```
public: property double DiscountAmount
{
    double get()
    {
        discountAmount = subtotal * discountPercent;
        return discountAmount;
    }
}
```

### 设置属性值的语句

```
Product->Code = txtProductCode->Text;
```

### 获取属性值的语句

```
String^ code = product->Code;
```

### 描述

- 您使用属性来获取和设置与对象关联的数据值。通常，每个属性都有一个对应的私有实例变量来存储属性的值。
- 通常，属性和相关实例变量使用相同的名称，但属性名称以大写字母开头（Pascal 表示法），而实例变量名称以小写字母开头（camel 表示法）。
- 您可以编写 get 访问器来检索属性的值。通常，get 访问器只是返回存储属性值的实例变量的值。
- 您可以编写 set 访问器来设置属性的值。通常，set 访问器只是将通过 value 参数传递的值分配给存储属性值的实例变量。
- 同时具有 get 和 set 访问器的属性称为读写属性。只有 get 访问器的属性称为只读属性。只有 set 访问器的属性称为只写属性。

## 如何编写方法

图 12-8 展示了如何为类编写方法。由于编写方法的基础知识在第 6 章中已介绍，因此本图中的大部分信息对您来说应该是复习内容。事实上，本图仅介绍了两种新技术。第一种是在方法声明中使用 public 访问说明符，这使得方法可供其他类使用。

第二种是重载的概念。当您重载方法时，会编写两个或多个同名方法，但具有独特的参数组合。换句话说，您会编写具有独特签名的方法。

要使方法签名唯一，该方法必须与同名的其他方法具有不同数量的参数，或者至少一个参数必须具有不同的数据类型。请注意，参数名称不是签名的一部分。因此，仅使用不同的名称不足以使签名唯一。另外，返回类型也不是签名的一部分。结果，您无法创建具有相同名称和参数但不同返回类型的两个方法。

重载的目的是为给定方法提供多种调用方式。例如，本图展示了 GetDisplayText 方法的两个版本。第一个是您在图 12-3 中看到的接受名为 sep 的参数的版本。第二个不接受此参数。相反，它使用逗号和空格来分隔代码、价格和描述。

当您引用重载方法时，您指定的参数数量及其类型决定执行哪个版本的方法。本图中调用 GetDisplayText 方法的两个语句说明了此工作原理。因为第一个语句指定了一个参数，所以它将导致执行接受参数的 GetDisplayText 方法版本。相比之下，第二个语句不指定参数，因此它将导致执行不接受参数的 GetDisplayText 方法版本。

在第 3 章中，您学到，如果在代码编辑器中键入方法名后跟左括号，Visual Studio 的 IntelliSense 功能将显示方法参数列表。不过，您可能没有意识到，如果参数列表左侧出现上下箭头，则表示该方法已重载。然后，您可以单击上下箭头或按上下箭头键在一个重载方法和另一个重载方法之间移动。

这也适用于用户定义类中的重载方法。例如，本图中的插图展示了 IntelliSense 功能如何显示重载的 GetDisplayText 方法。在这种情况下，将显示两个方法中的第一个。

