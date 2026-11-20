

```java
// Fig. 10.8: BasePlusCommissionEmployee.java
// BasePlusCommissionEmployee class extends CommissionEmployee.

public class BasePlusCommissionEmployee extends CommissionEmployee {
   private double baseSalary; // base salary per week

   // constructor
   public BasePlusCommissionEmployee(String firstName, String lastName,
      String socialSecurityNumber, double grossSales,
      double commissionRate, double baseSalary) {
      super(firstName, lastName, socialSecurityNumber,
         grossSales, commissionRate);

      if (baseSalary < 0.0) { // validate baseSalary
         throw new IllegalArgumentException(
            "Base salary must be >= 0.0");
      }

      this.baseSalary = baseSalary;
   }

   // set base salary
   public void setBaseSalary(double baseSalary) {
      if (baseSalary < 0.0) { // validate baseSalary
         throw new IllegalArgumentException(
            "Base salary must be >= 0.0");
      }

      this.baseSalary = baseSalary;
   }

   // return base salary
   public double getBaseSalary() { return baseSalary; }

   // calculate earnings; override method earnings in CommissionEmployee
   @Override
   public double earnings() { return getBaseSalary() + super.earnings(); }

   // return String representation of BasePlusCommissionEmployee object
   @Override
   public String toString() {
      return String.format("%s: %s\n%s: %s\n%s: %s\n%s: %.2f\n%s: %s\n%s: %.2f",
         "base-salaried", super.toString(),
         "base salary", getBaseSalary());
   }
}
```

图 10.8 | BasePlusCommissionEmployee 类继承自 CommissionEmployee 类。

## 10.5.6 多态处理、instanceof 运算符和向下转型

要测试我们的 Employee 层次结构，图 10.9 中的应用程序分别创建四个具体类 SalariedEmployee、HourlyEmployee、CommissionEmployee 和 BasePlusCommissionEmployee 的对象。程序首先通过每个对象自身的类型变量以非多态方式操作这些对象，然后使用 Employee 变量数组以多态方式操作。在多态处理对象时，程序将每个 BasePlusCommissionEmployee 的基本工资提高 10%——这需要在运行时确定对象的类型。最后，程序以多态方式确定并输出 Employee 数组中每个对象的类型。第 7–16 行分别创建四个具体 Employee 子类的对象。第 20–28 行以多态方式输出这些对象的字符串表示和收入。当对象作为带有 %s 格式说明符的字符串输出时，printf 会隐式调用每个对象的 toString 方法。

```java
// Fig. 10.9: PayrollSystemTest.java
// Employee hierarchy test program.

public class PayrollSystemTest {
public static void main(String[] args) {
// create subclass objects
SalariedEmployee salariedEmployee =
new SalariedEmployee("John", "Smith", "111-11-1111", 800.00);

HourlyEmployee hourlyEmployee =
new HourlyEmployee("Karen", "Price", "222-22-2222", 16.75, 40);

CommissionEmployee commissionEmployee =
new CommissionEmployee(
"Sue", "Jones", "333-33-3333", 10000, .06);

BasePlusCommissionEmployee basePlusCommissionEmployee =
new BasePlusCommissionEmployee(
"Bob", "Lewis", "444-44-4444", 5000, .04, 300);

System.out.printf("Employees processed individually:");

System.out.printf("%n%s%n%s: $%,.2f%n", salariedEmployee,
"earned", salariedEmployee.earnings());
System.out.printf("%n%s%n%s: $%,.2f%n", hourlyEmployee,
"earned", hourlyEmployee.earnings());
System.out.printf("%n%s%n%s: $%,.2f%n", commissionEmployee,
"earned", commissionEmployee.earnings());
System.out.printf(
"%n%s%n%s: $%,.2f%n", basePlusCommissionEmployee,
"earned", basePlusCommissionEmployee.earnings());

// create four-element Employee array
Employee[] employees = new Employee[4];

// initialize array with Employees
employees[0] = salariedEmployee;
employees[1] = hourlyEmployee;
employees[2] = commissionEmployee;
employees[3] = basePlusCommissionEmployee;

System.out.printf("Employees processed polymorphically:%n%n");

// generically process each element in array employees
for (Employee currentEmployee : employees) {
System.out.println(currentEmployee); // invokes toString

// determine whether element is a BasePlusCommissionEmployee
if ( currentEmployee instanceof BasePlusCommissionEmployee ) {
   // downcast Employee reference to
   // BasePlusCommissionEmployee reference
   BasePlusCommissionEmployee employee =
      (BasePlusCommissionEmployee) currentEmployee;

   employee.setBaseSalary( 1.10 * employee.getBaseSalary() );

   System.out.printf(
      "new base salary with 10%% increase is: $%,.2f%n",
      employee.getBaseSalary() );
   }

   System.out.printf(
      "earned $%,.2f%n%n", currentEmployee.earnings() );
   }

   // get type name of each object in employees array
   for ( int j = 0; j < employees.length; j++ ) {
      System.out.printf( "Employee %d is a %s%n", j,
         employees[ j ].getClass().getName() );
   }
}
}
```

单独处理的员工：

受薪员工：John Smith
社会安全号码：111-11-1111
周薪：$800.00
收入 $800.00

小时工员工：Karen Price
社会安全号码：222-22-2222
时薪：$16.75；工作小时数：40.00
收入 $670.00

佣金员工：Sue Jones
社会安全号码：333-33-3333
总销售额：$10,000.00；佣金率：0.06
收入 $600.00

有基本工资的佣金员工：Bob Lewis
社会安全号码：444-44-4444
总销售额：$5,000.00；佣金率：0.04；基本工资：$300.00
收入 $800.00

多态处理的员工：

受薪员工：John Smith
社会安全号码：111-11-1111
周薪：$800.00
收入 $800.00

小时工员工：Karen Price
社会安全号码：222-22-2222
时薪：$16.75；工作小时数：40.00
收入 $670.00

佣金员工：Sue Jones
社会安全号码：333-33-3333
总销售额：$10,000.00；佣金率：0.06
收入 $600.00

有基本工资的佣金员工：Bob Lewis
社会安全号码：444-44-4444
总销售额：$5,000.00；佣金率：0.04；基本工资：$300.00
增加 10% 后的新基本工资为：$330.00
收入 $530.00

员工 0 是 SalariedEmployee
员工 1 是 HourlyEmployee
员工 2 是 CommissionEmployee
员工 3 是 BasePlusCommissionEmployee

图 10.9 | Employee 层次结构测试程序。（第 3 部分，共 3 部分）

### 创建员工数组

第 31 行声明 employees 并将其赋值为包含四个 Employee 变量的数组。第 34–37 行分别将数组元素赋值为 SalariedEmployee、HourlyEmployee、CommissionEmployee 和 BasePlusCommissionEmployee 的引用。这些赋值是允许的，因为 SalariedEmployee 是 Employee，HourlyEmployee 是 Employee，CommissionEmployee 是 Employee，BasePlusCommissionEmployee 也是 Employee。因此，我们可以将 SalariedEmployee、HourlyEmployee、CommissionEmployee 和 BasePlusCommissionEmployee 对象的引用赋值给超类 Employee 变量，尽管 Employee 是抽象类。

### 多态处理员工

第 42–61 行遍历数组 employees，并使用 Employee 变量 currentEmployee 调用 toString 和 earnings 方法，currentEmployee 在每次迭代中被赋值为数组中不同 Employee 的引用。输出说明，每个类的特定方法确实被调用。对 toString 和 earnings 方法的所有调用都在执行时根据 currentEmployee 所引用对象的类型进行解析。此过程称为动态绑定或晚期绑定。例如，第 43 行隐式调用 currentEmployee 所引用对象的 toString 方法。由于动态绑定，Java 在执行时而非编译时决定调用哪个类的 toString 方法。只能通过 Employee 变量调用 Employee 类的方法（Employee 当然还包括 Object 类的方法）。超类引用只能用于调用超类的方法——子类方法以多态方式调用。

### 对 BasePlusCommissionEmployee 执行类型特定操作

我们对 BasePlusCommissionEmployee 对象执行类型特定处理——在运行时遇到这些对象时，我们将其基本工资提高 10%。在处理

