

从实现类指向接口的空心箭头。图 10.10 的图示表明，类 Invoice 和 Employee 各自实现接口 Payable。与图 10.2 的类图一样，类 Employee 以斜体显示，表明它是抽象类。具体类 SalariedEmployee 扩展 Employee，继承其超类与接口 Payable 的实现关系。

![](img/4280821619cd5e3c795c4b5e26f298e0_487_0.png)

**图 10.10** | Payable 层次 UML 类图。

## 10.9.2 接口 Payable

接口 Payable 的声明始于图 10.11 的第 4 行，使用 interface 关键字。该接口包含名为 getPaymentAmount 的公共抽象方法。接口方法默认是公共和抽象的，因此无需显式声明。接口 Payable 只有一个方法，但接口可以包含任意数量的方法。此外，方法 getPaymentAmount 没有参数，但接口方法可以有参数。接口还可以包含 final 静态常量。

> **良好编程实践 10.2**
> 声明接口方法时显式使用 public 和 abstract，以明确您的意图。如您将在第 10.10-10.11 节中看到，Java SE 8 和 Java SE 9 允许接口中包含其他类型的方法。

```
1 // Fig. 10.11: Payable.java
2 // Payable interface declaration.
3
4 public interface Payable {
5    public abstract double getPaymentAmount(); // no implementation
6 }
```

图 10.11 | Payable 接口声明。

## 10.9.3 类 Invoice

类 Invoice（图 10.12）表示一个简单的发票，仅包含一种零件的账单信息。该类声明私有实例变量 partNumber、partDescription、quantity 和 pricePerItem（第 5–8 行），分别表示零件编号、零件描述、订购的零件数量和每件价格。类 Invoice 还包含一个构造函数（第 11–26 行）、get 方法（第 29–38 行）和一个 toString 方法（第 41–46 行），用于返回 Invoice 对象的 String 表示。

```
// Fig. 10.12: Invoice.java
// Invoice class that implements Payable.

public class Invoice implements Payable {
	private final String partNumber;
	private final String partDescription;
	private final int quantity;
	private final double pricePerItem;

	// constructor
	public Invoice(String partNumber, String partDescription, int quantity,
	double pricePerItem) {
		if (quantity < 0) { // validate quantity
			throw new IllegalArgumentException(
				"Quantity must be >= 0");
		}

		if (pricePerItem < 0.0) { // validate pricePerItem
			throw new IllegalArgumentException(
				"Price per item must be >= 0");
		}

		this.quantity = quantity;
		this.partNumber = partNumber;
		this.partDescription = partDescription;
		this.pricePerItem = pricePerItem;
	}

	// get part number
	public String getPartNumber() { return partNumber; }

	// get description
	public String getPartDescription() { return partDescription; }

	// get quantity
	public int getQuantity() { return quantity; }

	// get price per item
	public double getPricePerItem() { return pricePerItem; }

	// return String representation of Invoice object
	@Override
	public String toString() {
		return String.format("%s: %s%n%s: %s%n%s: %d%n%s: %.2f", "invoice", "part number", getPartNumber(), getPartDescription(),
			"quantity", getQuantity(), "price per item", getPricePerItem());
	}

```

图 10.12 | 实现 Payable 的 Invoice 类。（第 1 部分，共 2 部分）

```
// method required to carry out contract with interface Payable
@Override
public double getPaymentAmount() {
   return getQuantity() * getPricePerItem(); // calculate total cost
}
}
}
```

图 10.12 | 实现 Payable 的 Invoice 类。（第 2 部分，共 2 部分）

第 4 行表明类 Invoice 实现接口 Payable。与所有类一样，类 Invoice 也 *隐式地* 扩展 Object。类 Invoice 实现接口 Payable 中的唯一抽象方法——方法 getPaymentAmount 在第 49–52 行声明。该方法计算支付发票所需的总金额。该方法将 quantity 和 pricePerItem 的值（通过相应的 get 方法获取）相乘并返回结果。该方法满足接口 Payable 中此方法的实现要求——我们已与编译器履行了 *接口契约*。

一个类只能扩展一个其他类，但可以实现多个接口 Java 不允许子类从多个超类继承，但允许一个类从一个超类继承并实现其所需的任意数量的接口。要实现多个接口，请在类声明的 implements 关键字后使用逗号分隔的接口名称列表，如下所示：

```
public class ClassName extends SuperclassName implements FirstInterface,
   SecondInterface, ...
```

> **软件工程观察 10.9**
> 实现多个接口的类的所有对象与每个已实现的接口类型都具有 is-a 关系。

类 ArrayList（第 7.16 节）是实现多个接口的许多 Java API 类之一。例如，ArrayList 实现接口 Iterable，这使得增强 for 语句可以遍历 ArrayList 的元素。ArrayList 还实现接口 List（第 16.6 节），该接口声明了可对任何表示项目列表的对象调用的常用方法（如 add、remove 和 contains）。

## 10.9.4 修改类 Employee 以实现接口 Payable

我们现在修改类 Employee 以实现接口 Payable（图 10.13）。此类声明与图 10.4 的声明相同，有两个例外：

- 图 10.13 的第 4 行表明类 Employee 现在实现 Payable。
- 第 38 行实现接口 Payable 的 getPaymentAmount 方法。

请注意，getPaymentAmount 只是调用 Employee 的抽象方法 earnings。在执行时，当在 Employee 子类的对象上调用 getPaymentAmount 时，getPaymentAmount 会调用该子类的具体 earnings 方法，该方法知道如何计算该子类型对象的收入。

```
// Fig. 10.13: Employee.java
// Employee abstract superclass that implements Payable.

public abstract class Employee implements Payable {
   private final String firstName;
   private final String lastName;
   private final String socialSecurityNumber;

   // constructor
   public Employee(String firstName, String lastName,
      String socialSecurityNumber) {
      this.firstName = firstName;
      this.lastName = lastName;
      this.socialSecurityNumber = socialSecurityNumber;
   }

   // return first name
   public String getFirstName() {return firstName;}

   // return last name
   public String getLastName() {return lastName;}

   // return social security number
   public String getSocialSecurityNumber() {
      return socialSecurityNumber;
   }

   // return String representation of Employee object
   @Override
   public String toString() {
      return String.format(
         "%s %s\n%s: %s\n%s: %s\n%s: %s",
         getFirstName(), getLastName(),
         "social security number:", getSocialSecurityNumber());
   }

   // abstract method must be overridden by concrete subclasses
   public abstract double getPaymentAmount(); // no implementation here

   // implementing getPaymentAmount here enables the entire Employee
   // class hierarchy to be used in an app that processes Payables
   public double getPaymentAmount() {return earnings();}
}
```

图 10.13 | 实现 Payable 的 Employee 抽象超类。

Employee 子类和接口 Payable

当类实现接口时，与继承适用的相同 is-a 关系。类 Employee 实现 Payable，因此我们可以说 Employee 是一个 Payable，因而任何 Employee 子类的对象也是一个 Payable。因此，如果我们使用图 10.13 中的新 Employee 超类更新第 10.5 节的类层次结构，那么 SalariedEmployees、HourlyEmployees、CommissionEmployees 和 BasePlusCommissionEmployees 都是 Payable 对象。正如我们可以将 SalariedEmployee 子类对象的引用赋给超类 Employee 变量一样，我们可以将 SalariedEmployee 对象（或任何其他 Employee 派生类对象）的引用赋给 Payable 变量。Invoice im-

