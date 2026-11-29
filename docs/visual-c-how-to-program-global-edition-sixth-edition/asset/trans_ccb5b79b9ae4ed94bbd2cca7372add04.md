
实现接口 IPayable。然后我们修改类 Employee，使其也实现接口 IPayable。

类 Invoice 和类 Employee 都表示公司需要能够计算支付金额的事物。两个类都实现 IPayable，因此应用可以对 Invoice 对象和 Employee 对象均调用方法 GetPaymentAmount。这使得我们公司的应付账款应用所需的对 Invoices 和 Employees 的多态处理成为可能。

### 良好编程实践 12.1
按照惯例，接口名称以 I 开头（例如，IPayable）。这有助于区分接口和类，提高代码可读性。

### 良好编程实践 12.2
在接口中声明方法时，应选择以通用方式描述方法目的的名称，因为该方法可能由大量不相关的类实现。

## 包含接口的 UML 图

图 12.10 中的 UML 类图显示了我们应付账款应用中使用的接口和类层次结构。层次结构始于接口 IPayable。UML 通过在接口名称上方将单词 "interface" 放在双书名号（《和》）中来区分接口和类。UML 通过实现关系来表达类与接口之间的关系。类被认为"实现"（即实现）接口。类图将实现关系建模为从实现类指向接口的带空心箭头的虚线箭头。图 12.10 中的图表明，类 Invoice 和类 Employee 各自实现（即实现）接口 IPayable。与图 12.2 的类图一样，类 Employee 以斜体显示，表明它是抽象类。具体类 SalariedEmployee 继承 Employee 并继承其基类与接口 IPayable 的实现关系。图 12.10 可以包含第 12.5 节的完整 Employee 类层次结构——为了保持即将出现的示例简洁，我们未包含类 HourlyEmployee、CommissionEmployee 和 BasePlusCommissionEmployee。

![](img/0bb58a0bf8cd9ce396869b1f2d921360_535_0.png)

图 12.10 | IPayable 接口和类层次结构 UML 类图。

## 12.7.2 声明接口 IPayable

接口 IPayable 的声明始于图 12.11 的第 3 行。接口 IPayable 包含公共抽象方法 GetPaymentAmount（第 5 行）。该方法不能显式声明为 public 或 abstract。接口可以有任意数量的成员，接口方法可以有参数。

```csharp
// Fig. 12.11: IPayable.cs
// IPayable interface declaration.
public interface IPayable
{
   decimal GetPaymentAmount(); // calculate payment; no implementation
}
```

![](img/0bb58a0bf8cd9ce396869b1f2d921360_536_0.png)

## 12.7.3 创建类 Invoice

我们现在创建类 Invoice（图 12.12）来表示一种简单的发票，其中包含一种零件的账单信息。该类包含属性 PartNumber（第 7 行）、PartDescription（第 8 行）、Quantity（第 23–39 行）和 PricePerItem（第 42–58 行），分别指示零件编号、零件描述、订购的零件数量和每件价格。类 Invoice 还包含一个构造函数（第 13–20 行）和一个 ToString 方法（第 61–63 行），用于返回 Invoice 对象的字符串表示形式。属性 Quantity 和 PricePerItem 的 set 访问器确保只能为 quantity 和 pricePerItem 赋非负值。

```csharp
// Fig. 12.12: Invoice.cs
// Invoice class implements IPayable.
using System;

public class Invoice : IPayable
{
   public string PartNumber { get; }
   public string PartDescription { get; }
   private int quantity;
   private decimal pricePerItem;

   // four-parameter constructor
   public Invoice(string partNumber, string partDescription, int quantity,
      decimal pricePerItem)
   {
      PartNumber = partNumber;
      PartDescription = partDescription;
      Quantity = quantity; // validate quantity
      PricePerItem = pricePerItem; // validate price per item
   }

// property that gets and sets the quantity on the invoice
public int Quantity
{
   get
   {
      return quantity;
   }

   set
   {
      if (value < 0) // validation
      {
         throw new ArgumentOutOfRangeException(nameof(value),
         value, $"{nameof(Quantity)} must be >= 0");
      }

      quantity = value;
   }
}

// property that gets and sets the price per item
public decimal PricePerItem
{
   get
   {
      return pricePerItem;
   }

   set
   {
      if (value < 0) // validation
      {
         throw new ArgumentOutOfRangeException(nameof(value),
         value, $"{nameof(PricePerItem)} must be >= 0");
      }

      pricePerItem = value;
   }
}

// return string representation of Invoice object
public override string ToString() =>
   $"Invoice:\npart number: {PartNumber}\n{PartDescription}\n" +
   $"{quantity} quantity x {pricePerItem:C}";

// method required to carry out contract with interface IPayable
public decimal GetPaymentAmount() => Quantity * PricePerItem;
}
```

图 12.12 | 类 Invoice 实现 IPayable。（第 2 部分，共 2 部分）。

第 5 行表明类 Invoice 实现接口 IPayable。与所有类一样，类 Invoice 也隐式继承自类 object。类的所有对象都可以实现多个接口，在这种情况下，它们与每个已实现的接口类型具有 is-a 关系。

若要实现多个接口，请在类声明的冒号 (:) 之后使用逗号分隔的接口名称列表，如下所示

```csharp
public class ClassName : BaseClassName, FirstInterface, SecondInterface, ...
```

当类从基类继承并实现一个或多个接口时，类声明必须在任何接口名称之前列出基类名称。

### 软件工程观察 12.6
C# 不允许派生类从多个基类继承，但允许类从基类继承并实现任意数量的接口。

类 Invoice 实现接口 IPayable 中的唯一方法——方法 GetPaymentAmount 在第 66 行声明。该方法计算支付发票所需的金额。该方法将 quantity 和 pricePerItem 的值（通过相应属性获取）相乘并返回结果。该方法满足接口 IPayable 中方法的实现要求——我们已与编译器履行了接口契约。

## 12.7.4 修改类 Employee 以实现接口 IPayable

我们现在修改类 Employee 以实现接口 IPayable（图 12.13）。此类声明与图 12.4 中的声明相同，有两个例外：

- 图 12.13 的第 3 行表明类 Employee 现在实现接口 IPayable。
- 第 27 行实现接口 IPayable 的 GetPaymentAmount 方法。

请注意，GetPaymentAmount 只是调用 Employee 的抽象方法 Earnings。在执行时，当在 Employee 派生类的对象上调用 GetPaymentAmount 时，GetPaymentAmount 会调用该类的具体 Earnings 方法，该方法知道如何计算该派生类类型对象的收入。

```csharp
// Fig. 12.13: Employee.cs
// Employee abstract base class that implements interface IPayable.
public abstract class Employee : IPayable
{
   public string FirstName { get; }
   public string LastName { get; }
   public string SocialSecurityNumber { get; }

   // three-parameter constructor
   public Employee(string firstName, string lastName,
      string socialSecurityNumber)
   {
      FirstName = firstName;
      LastName = lastName;
      SocialSecurityNumber = socialSecurityNumber;
   }

// return string representation of Employee object, using properties
public override string ToString() => $"{FirstName} {LastName}\n" +
    $"social security number: {SocialSecurityNumber}";
// abstract method overridden by derived classes
public abstract decimal Earnings(); // no implementation here
// implementing GetPaymentAmount here enables the entire Employee
// class hierarchy to be used in an app that processes IPayables
public decimal GetPaymentAmount() => Earnings();
}
```

图 12.13 | 实现接口 IPayable 的 Employee 抽象基类。（第 1 部分，共 2 部分）

图 12.13 实现接口 IPayable 的 Employee 抽象基类。（第 2 部分，共 2 部分）

## Employee 的派生类和接口 IPayable

当类实现接口时，适用与继承相同的 is-a 关系。类 Employee 实现 IPayable，因此我们可以说 Employee 是一个 IPayable，因而 Employee 派生类的任何对象也都是 IPayable。因此，如果我们使用图 12.13 中的新 Employee 类更新第 12.5 节的类层次结构，那么 SalariedEmployees、HourlyEmployees、CommissionEmployees 和 BasePlusCommissionEmployees 都是 IPayable 对象。正如我们可以将 SalariedEmployee 派生类对象的引用赋给基类 Employee 变量一样，我们可以将 SalariedEmployee 对象（或任何其他 Employee 派生类对象）的引用赋给 IPayable 变量。Invoice 实现 IPayable，因此 Invoice 对象也是 IPayable 对象，我们可以将 Invoice 对象的引用赋给 IPayable 变量。

### 软件工程观察 12.7
继承和接口在实现 is-a 关系方面相似。实现接口的类的对象可以被视为该接口类型的对象。实现接口的类的任何派生类的对象也可以被视为该接口类型的对象。

### 软件工程观察 12.8
基类与派生类之间以及接口与实现它们的类之间存在的 is-a 关系，在将对象传递给方法时依然成立。当方法参数接收基类或接口类型的参数时，该方法会多态地处理作为参数接收到的对象。

## 12.7.5 使用接口 IPayable 多态地处理 Invoices 和 Employees

PayableInterfaceTest（图 12.14）说明接口 IPayable 可用于在单个应用中多态地处理一组 Invoices 和 Employees。第 12–16 行创建一个名为 payableObjects 的 List<IPayable>，并用四个新对象对其进行初始化——两个 Invoice 对象（第 13–14 行）和两个 SalariedEmployee 对象（第 15–16 行）。这些赋值是允许的，因为 Invoice 是 IPayable，SalariedEmployee 是 Employee，而 Employee 是 IPayable。第 22–28 行使用 foreach 语句多态地处理 payableObjects 中的每个 IPayable 对象，将对象作为字符串显示，并显示应付款项。第 25 行隐式调用方法 ToString，使用
