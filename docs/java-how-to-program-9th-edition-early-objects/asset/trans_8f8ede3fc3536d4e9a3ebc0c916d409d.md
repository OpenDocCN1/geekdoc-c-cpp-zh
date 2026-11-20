
通过 toString 获取的更新员工信息：
佣金员工：Sue Jones
社会安全号码：222-22-2222
总销售额：500.00
佣金率：0.10

### 图 9.5 | CommissionEmployee 类测试程序。（第 2 部分，共 2 部分）

## 9.4.2 创建和使用 BasePlusCommissionEmployee 类

我们现在通过声明和测试（一个全新且独立的）类 BasePlusCommissionEmployee（图 9.6）来介绍继承的第二部分，该类包含名、姓、社会安全号码、总销售额、佣金率和基本工资。类 BasePlusCommissionEmployee 的公共服务包括 BasePlusCommissionEmployee 构造函数（第 15–25 行）以及方法 earnings（第 112–115 行）和 toString（第 118–127 行）。第 28–109 行为类的私有实例变量（在第 7–12 行声明）firstName、lastName、socialSecurityNumber、grossSales、commissionRate 和 baseSalary 声明私有 get 和 set 方法。这些变量和方法封装了基薪佣金员工的所有必要特征。请注意本类与类 CommissionEmployee（图 9.4）之间的相似性——在本示例中，我们暂不利用这种相似性。

```java
// Fig. 9.6: BasePlusCommissionEmployee.java
// BasePlusCommissionEmployee class represents an employee who receives
// a base salary in addition to commission.

public class BasePlusCommissionEmployee
{
   private String firstName;
   private String lastName;
   private String socialSecurityNumber;
   private double grossSales; // gross weekly sales
   private double commissionRate; // commission percentage
   private double baseSalary; // base salary per week

   // six-argument constructor
   public BasePlusCommissionEmployee( String first, String last,
      String ssn, double sales, double rate, double salary )
   {
      // implicit call to Object constructor occurs here
      firstName = first;
      lastName = last;
      socialSecurityNumber = ssn;
      setGrossSales( sales ); // validate and store gross sales
      setCommissionRate( rate ); // validate and store commission rate
      setBaseSalary( salary ); // validate and store base salary
   } // end six-argument BasePlusCommissionEmployee constructor
```

### 图 9.6 | BasePlusCommissionEmployee 类表示一个除了佣金之外还获得基本工资的员工。（第 1 部分，共 3 部分）

```java
26 // set first name
27 public void setFirstName( String first )
28 {
29 firstName = first; // should validate
30 }
31 // end method setFirstName

32
33 // return first name
34 public String getFirstName()
35 {
36 return firstName;
37 }
38 // end method getFirstName

39
40 // set last name
41 public void setLastName( String last )
42 {
43 lastName = last; // should validate
44 }
45 // end method setLastName

46
47 // return last name
48 public String getLastName()
49 {
50 return lastName;
51 }
52 // end method getLastName

53
54 // set social security number
55 public void setSocialSecurityNumber( String ssn )
56 {
57 socialSecurityNumber = ssn; // should validate
58 }
59 // end method setSocialSecurityNumber

60
61 // return social security number
62 public String getSocialSecurityNumber()
63 {
64 return socialSecurityNumber;
65 }
66 // end method getSocialSecurityNumber

67
68 // set gross sales amount
69 public void setGrossSales( double sales )
70 {
71 if ( sales >= 0.0 )
72 grossSales = sales;
73 else
74 throw new IllegalArgumentException(
75 "Gross sales must be >= 0.0" );
76 }
77 // end method setGrossSales
```

### 图 9.6 | BasePlusCommissionEmployee 类表示一个除了佣金之外还获得基本工资的员工。（第 2 部分，共 3 部分）

```java
// set commission rate
public void setCommissionRate( double rate )
{
   if ( rate > 0.0 && rate < 1.0 )
      commissionRate = rate;
   else
      throw new IllegalArgumentException(
         "Commission rate must be > 0.0 and < 1.0" );
} // end method setCommissionRate

// return commission rate
public double getCommissionRate()
{
   return commissionRate;
} // end method getCommissionRate

// set base salary
public void setBaseSalary( double salary )
{
   if ( salary >= 0.0 )
      baseSalary = salary;
   else
      throw new IllegalArgumentException(
         "Base salary must be >= 0.0" );
} // end method setBaseSalary

// return base salary
public double getBaseSalary()
{
   return baseSalary;
} // end method getBaseSalary

// calculate earnings
public double earnings()
{
   return baseSalary + ( commissionRate * grossSales );
} // end method earnings

// return String representation of BasePlusCommissionEmployee
@Override // indicates that this method overrides a superclass method
public String toString()
{
   return String.format(
      "%s: %s%n%s: %n%s: %.2f%n%s: %.2f",
      "base-salaried commission employee", firstName, lastName,
      "social security number", socialSecurityNumber,
      "gross sales", grossSales, "commission rate", commissionRate,
      "base salary", baseSalary );
} // end method toString
} // end class BasePlusCommissionEmployee
```

### 图 9.6 | BasePlusCommissionEmployee 类表示一个除了佣金之外还获得基本工资的员工。（第 3 部分，共 3 部分）

类 BasePlusCommissionEmployee 在第 5 行未指定“extends Object”，因此该类隐式继承 Object。同样，如同类 CommissionEmployee 的构造函数（图 9.4 的第 13–22 行），类 BasePlusCommissionEmployee 的构造函数也隐式调用类 Object 的默认构造函数，如第 18 行的注释所述。

类 BasePlusCommissionEmployee 的 earnings 方法（第 112–115 行）返回将 BasePlusCommissionEmployee 的基本工资与佣金率和员工总销售额的乘积相加的结果。

类 BasePlusCommissionEmployee 重写 Object 方法 toString 以返回包含 BasePlusCommissionEmployee 信息的字符串。再次，我们使用格式说明符 %.2f 将总销售额、佣金率和基本工资格式化为小数点右侧两位精度（第 122 行）。

### 测试类 BasePlusCommissionEmployee

图 9.7 测试类 BasePlusCommissionEmployee。第 9–11 行创建一个 BasePlusCommissionEmployee 对象，并将 "Bob"、"Lewis"、"333-33-3333"、5000、.04 和 300 分别作为名、姓、社会安全号码、总销售额、佣金率和基本工资传递给构造函数。第 16–27 行使用 BasePlusCommissionEmployee 的 get 方法检索对象的实例变量值以供输出。第 29 行调用对象的 setBaseSalary 方法以更改基本工资。方法 setBaseSalary（图 9.6，第 88–91 行）确保实例变量 baseSalary 不会被赋予负值。图 9.7 的第 31–33 行显式调用方法 toString 以获取对象的字符串表示。

```java
1 // Fig. 9.7: BasePlusCommissionEmployeeTest.java
2 // BasePlusCommissionEmployee test program.
3
4 public class BasePlusCommissionEmployeeTest
5 {
6 public static void main( String[] args )
7 {
8 // instantiate BasePlusCommissionEmployee object
9 BasePlusCommissionEmployee employee =
10 new BasePlusCommissionEmployee(
11 "Bob", "Lewis", "333-33-3333", 5000, .04, 300 );
12
13 // get base-salaried commission employee data
14 System.out.println(
15 "Employee information obtained by get methods: \n" );
16 System.out.printf( "%s %s", "First name is",
17 employee.getFirstName() );
18 System.out.printf( "%s %s", "Last name is",
19 employee.getLastName() );
20 System.out.printf( "%s %s\n", "Social security number is",
21 employee.getSocialSecurityNumber() );
22 System.out.printf( "%s %.2f\n", "Gross sales is",
23 employee.getGrossSales() );
24 System.out.printf( "%s %.2f\n", "Commission rate is",
25 employee.getCommissionRate() );
26 System.out.printf( "%s %.2f\n", "Base salary is",
27 employee.getBaseSalary() );
28
29 employee.setBaseSalary( 1000 ); // set base salary
30
31 System.out.printf( "%s\n%s\n%s\n",
32 "Updated employee information obtained by toString",
33 employee.toString() );
34 } // end main
35 } // end class BasePlusCommissionEmployeeTest
```

通过 get 方法获取的员工信息：
名是 Bob
姓是 Lewis
社会安全号码是 333-33-3333
总销售额是 5000.00
佣金率是 0.04
基本工资是 300.00

通过 toString 获取的更新员工信息：

基薪佣金员工：Bob Lewis
社会安全号码：333-33-3333
总销售额：5000.00
佣金率：0.04
基本工资：1000.00

### 图 9.7 | BasePlusCommissionEmployee 测试程序。（第 2 部分，共 2 部分）

### 关于类 BasePlusCommissionEmployee 的说明

类 BasePlusCommissionEmployee 的大部分代码（图 9.6）与类 CommissionEmployee（图 9.4）的代码相似或相同。例如，私有实例变量 firstName 和 lastName 以及方法 setFirstName、getFirstName、setLastName 和 getLastName 与类 CommissionEmployee 中的相同。这两个类还都包含私有实例变量 socialSecurityNumber、commissionRate 和 grossSales，以及相应的 get 和 set 方法。此外，BasePlusCommissionEmployee 构造函数几乎与类 CommissionEmployee 的构造函数相同，只是 BasePlusCommissionEmployee 的构造函数还会设置基本工资。添加到类 BasePlusCommissionEmployee 的其他内容是私有实例变量 baseSalary 和方法 setBaseSalary 和 getBaseSalary。类 BasePlusCommissionEmployee 的 toString 方法与类 CommissionEmployee 的几乎相同，只是它还以小数点右侧两位精度输出实例变量 baseSalary。

我们实际上从类 CommissionEmployee 复制了代码并将其粘贴到类 BasePlusCommissionEmployee 中，然后修改类 BasePlusCommissionEmployee 以包含基本工资和操作基本工资的方法。这种“复制-粘贴”方法往往容易出错且耗时。更糟糕的是，它在整个系统中传播相同代码的副本，造成代码维护噩梦。有没有一种方法可以“吸收”一个类的实例变量和方法，使其成为其他类的一部分而无需重复代码？接下来，我们将回答这个问题，采用一种更优雅的构建类的方法，强调继承的优点。
