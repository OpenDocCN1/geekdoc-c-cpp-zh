

## 接口与抽象类

当没有默认实现可供继承时——即没有字段和默认方法实现——接口常被用来替代抽象类。与公有抽象类一样，接口通常也是公有类型。与公有类一样，公有接口必须声明在与接口同名且带有.java文件名扩展名的文件中。

## 标记接口

我们将在第17章“文件、流和对象序列化”中看到“标记接口”的概念——即没有方法或常量值的空接口。它们用于为类添加is-a关系。例如，在第17章中我们将讨论一种称为对象序列化的机制，它可以将对象转换为字节表示，并可将这些字节表示转换回对象。要使此机制与您的对象配合使用，您只需在类声明的第一行末尾添加implements Serializable来将它们标记为Serializable。然后，您的类的所有对象都与Serializable具有is-a关系。

## 10.7.1 开发可付费层次结构

要构建一个既能确定员工付款也能确定发票付款的应用程序，我们首先创建接口Payable，其中包含方法getPaymentAmount，该方法返回必须为实现该接口的任何类的对象支付的double金额。方法getPaymentAmount是Employee层次结构中方法earnings的通用版本——方法earnings专门为Employee计算付款金额，而getPaymentAmount可以应用于广泛的不相关对象。声明接口Payable后，我们引入实现接口Payable的类Invoice。然后我们修改类Employee，使其也实现接口Payable。最后，我们通过将SalariedEmployee方法earnings重命名为getPaymentAmount，来更新Employee子类SalariedEmployee以“适配”Payable层次结构。

### 良好编程实践 10.2

在接口中声明方法时，请选择以通用方式描述方法目的的方法名，因为该方法可能由许多不相关的类实现。

类Invoice和类Employee都代表公司必须能够计算付款金额的事物。这两个类都实现Payable接口，因此程序可以在Invoice对象和Employee对象上均调用方法getPaymentAmount。正如我们很快将看到的，这使得公司应付账款应用程序所需的对Invoice和Employee的多态处理成为可能。

图10.10中的UML类图显示了我们应付账款应用程序中使用的层次结构。该层次结构始于接口Payable。UML通过在接口名称上方将单词“interface”置于双书名号（《和》）中来区分接口和其他类。UML通过一种称为实现的关系来表达类与接口之间的关系。据说类“实现”（即实现）接口的方法。类图将实现建模为从实现类指向接口的带空心箭头的虚线箭头。图10.10中的图表明，类Invoice和类Employee各自实现（即实现）接口Payable。与图10.2的类图一样，类Employee以斜体显示，表明它是一个抽象类。具体类SalariedEmployee扩展Employee并继承其超类与接口Payable的实现关系。

![](img/7bdfb16b216e105fe58410de9f72b932_459_0.png)

图10.10 | Payable接口层次结构UML类图。

## 10.7.2 接口Payable

接口Payable的声明始于图10.11的第4行。接口Payable包含公有抽象方法getPaymentAmount（第6行）。该方法未显式声明为public或abstract。接口方法始终是public和abstract的，因此无需如此声明。接口Payable只有一个方法——接口可以有任意数量的方法。此外，方法getPaymentAmount没有参数，但接口方法可以有参数。接口还可以包含隐式为final和static的字段。

```
// Fig. 10.11: Payable.java
// Payable interface declaration.
public interface Payable
{
   double getPaymentAmount(); // calculate payment; no implementation
} // end interface Payable
```

图10.11 | Payable接口声明。

## 10.7.3 类Invoice

我们现在创建类Invoice（图10.12）来表示一种简单的发票，该发票仅包含一种零件的账单信息。该类声明私有实例变量partNumber、partDescription、quantity和pricePerItem（第6–9行），分别表示零件编号、零件描述、订购的零件数量和每件价格。类Invoice还包含一个构造方法（第12–19行）、操作类实例变量的get和set方法（第22–74行）以及返回Invoice对象String表示的toString方法（第77–83行）。方法setQuantity（第46–52行）和setPricePerItem（第61–68行）确保quantity和pricePerItem仅获取非负值。

```
1 // Fig. 10.12: Invoice.java
2 // Invoice class that implements Payable.
3
4 public class Invoice implements Payable
5 {
6 private String partNumber;
7 private String partDescription;
8 private int quantity;
9 private double pricePerItem;
10
11 // four-argument constructor
12 public Invoice( String part, String description, int count,
13 double price )
14 {
15 partNumber = part;
16 partDescription = description;
17 setQuantity( count ); // validate and store quantity
18 setPricePerItem( price ); // validate and store price per item
19 } // end four-argument Invoice constructor
20
21 // set part number
22 public void setPartNumber( String part )
23 {
24 partNumber = part; // should validate
25 } // end method setPartNumber
26
27 // get part number
28 public String getPartNumber()
29 {
30 return partNumber;
31 } // end method getPartNumber
32
33 // set description
34 public void setPartDescription( String description )
35 {
36 partDescription = description; // should validate
37 } // end method setPartDescription
38
39 // get description
40 public String getPartDescription()
41 {
42 return partDescription;
43 } // end method getPartDescription
44
45 // set quantity
46 public void setQuantity( int count )
47 {
48 if ( count >= 0 )
49 quantity = count;
50 else
51 throw new IllegalArgumentException( "Quantity must be >= 0" );
52 } // end method setQuantity
54 // get quantity
55 public int getQuantity()
56 {
57 return quantity;
58 } // end method getQuantity
59
60 // set price per item
61 public void setPricePerItem( double price )
62 {
63 if ( price >= 0.0 )
64 pricePerItem = price;
65 else
66 throw new IllegalArgumentException(
67 "Price per item must be >= 0.0" );
68 } // end method setPricePerItem
69
70 // get price per item
71 public double getPricePerItem()
72 {
73 return pricePerItem;
74 } // end method getPricePerItem
75
76 // return String representation of Invoice object
77 @Override
78 public String toString()
79 {
80 return String.format( "%s: %s\n%s: %s\n%s: %d\n%s: $%,.2f",
81 "invoice", "part number", getPartNumber(), getPartDescription(),
82 "quantity", getQuantity(), "price per item", getPricePerItem() );
83 } // end method toString
84
85 // method required to carry out contract with interface Payable
86 @Override
87 public double getPaymentAmount()
88 {
89 return getQuantity() * getPricePerItem(); // calculate total cost
90 } // end method getPaymentAmount
91 } // end class Invoice
```

图10.12 | 实现Payable的Invoice类。（第2部分，共2部分）。

第4行表明类Invoice实现接口Payable。与所有类一样，类Invoice也隐式扩展Object。Java不允许子类继承多个超类，但允许一个类继承一个超类并实现其所需的任意数量的接口。要实现多个接口，请在类声明中在implements后使用逗号分隔的接口名称列表，如下所示：

```
public class ClassName extends SuperclassName implements FirstInterface, SecondInterface, ...
```

> 软件工程观察 10.7 实现多个接口的类的所有对象都与每个已实现的接口类型具有is-a关系。

