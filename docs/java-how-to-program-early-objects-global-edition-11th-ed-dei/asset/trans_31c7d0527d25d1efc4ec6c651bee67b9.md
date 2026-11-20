

case, SalariedEmployee 的 toString 方法将简单地返回员工的全名和社会安全号码，这不能充分代表一个 SalariedEmployee。要生成 SalariedEmployee 的完整 String 表示，子类的 toString 方法返回 "salaried employee: " 后跟通过调用超类 toString 方法（第 41 行）获得的超类 Employee 特定信息（即，名、姓和社会安全号码）——这是代码复用的一个很好示例。SalariedEmployee 的 String 表示还包含通过调用该类的 getWeeklySalary 方法获得的员工周薪。

### 10.5.3 具体子类 HourlyEmployee

类 HourlyEmployee（图 10.6）也扩展 Employee（第 4 行）。该类包含一个构造函数（第 9–24 行），它接收名、姓、社会安全号码、时薪和工作小时数。第 27–33 行和第 39–46 行声明 set 方法，分别向实例变量 wage 和 hours 赋予新值。方法 setWage 确保 wage 非负，方法 setHours 确保 hours 的值在 0 到 168（一周的总小时数）之间（包含边界）。类 HourlyEmployee 还包含 get 方法（第 36 行和第 49 行），分别返回 wage 和 hours 的值；一个方法 earnings（第 52–60 行）用于计算 HourlyEmployee 的收入；以及一个方法 toString（第 63–68 行），它返回一个包含员工类型（"hourly employee: "）和员工特定信息的 String。与 SalariedEmployee 构造函数一样，HourlyEmployee 构造函数将名、姓和社会安全号码传递给超类 Employee 构造函数（第 11 行）以初始化私有实例变量。此外，方法 toString 调用超类方法 toString（第 66 行）以获取 Employee 特定信息（即，名、姓和社会安全号码）——这是另一个代码复用的好示例。

```java
// Fig. 10.6: HourlyEmployee.java
// HourlyEmployee class extends Employee.

public class HourlyEmployee extends Employee {
   private double wage; // wage per hour
   private double hours; // hours worked for week

   // constructor
   public HourlyEmployee(String firstName, String lastName,
      String socialSecurityNumber, double wage, double hours) {
      super(firstName, lastName, socialSecurityNumber);

      if (wage < 0.0) { // validate wage
         throw new IllegalArgumentException(
            "Hourly wage must be >= 0.0");
      }

      if ((hours < 0.0) || (hours > 168.0)) { // validate hours
         throw new IllegalArgumentException(
            "Hours worked must be >= 0.0 and <= 168.0");
      }

      this.wage = wage;
      this.hours = hours;
   }

   // set wage
   public void setWage(double wage) {
      if (wage < 0.0) { // validate wage
         throw new IllegalArgumentException(
            "Hourly wage must be >= 0.0");
      }
      this.wage = wage;
   }

   // return wage
   public double getWage() { return wage; }

   // set hours worked
   public void setHours(double hours) {
      if ((hours < 0.0) || (hours > 168.0)) { // validate hours
         throw new IllegalArgumentException(
            "Hours worked must be >= 0.0 and <= 168.0");
      }
      this.hours = hours;
   }

   // return hours worked
   public double getHours() { return hours; }

   // calculate earnings; override abstract method earnings in Employee
   @Override
   public double earnings() {
      if (getHours() < 40) { // no overtime
         return getWage() * getHours();
      } else {
         return 40 * getWage() + (getHours() - 40) * getWage() * 1.5;
      }
   }

   // return String representation of HourlyEmployee object
   @Override
   public String toString() {
      return String.format("Hourly employee: %s%n%s: $%,.2f; %s: %,.2f",
         super.toString(), "hourly wage", getWage(),
         "hours worked", getHours());
   }
}
```

图 10.6 | HourlyEmployee 类扩展 Employee。（第 2 部分，共 2 部分。）

### 10.5.4 具体子类 CommissionEmployee

类 CommissionEmployee（图 10.7）扩展类 Employee（第 4 行）。该类包含一个构造函数（第 9–25 行），它接收名、姓、社会安全号码、销售额和佣金率；set 方法（第 28–34 行和第 40–47 行）分别向实例变量 grossSales 和 commissionRate 赋予有效的新值；get 方法（第 37 行和第 50 行）检索这些实例变量的值；方法 earnings（第 53–56 行）用于计算 CommissionEmployee 的收入；以及方法 toString（第 59–65 行），它返回 "commission employee: " 后跟员工的特定信息。构造函数还将名、姓和社会安全号码传递给超类 Employee 的构造函数（第 12 行）以初始化 Employee 的私有实例变量。方法 toString 调用超类方法 toString（第 62 行）以获取 Employee 特定信息（即，名、姓和社会安全号码）。

```java
// Fig. 10.7: CommissionEmployee.java
// CommissionEmployee class extends Employee.

public class CommissionEmployee extends Employee {
   private double grossSales; // gross weekly sales
   private double commissionRate; // commission percentage

   // constructor
   public CommissionEmployee(String firstName, String lastName,
      String socialSecurityNumber, double grossSales,
      double commissionRate) {
      super(firstName, lastName, socialSecurityNumber);

      if (commissionRate <= 0.0 || commissionRate >= 1.0) // validate
         throw new IllegalArgumentException(
            "Commission rate must be > 0.0 and < 1.0");

      if (grossSales < 0.0) // validate
         throw new IllegalArgumentException("Gross sales must be >= 0.0");

      this.grossSales = grossSales;
      this.commissionRate = commissionRate;
   }

   // set gross sales amount
   public void setGrossSales(double grossSales) {
      if (grossSales < 0.0) // validate
         throw new IllegalArgumentException("Gross sales must be >= 0.0");

      this.grossSales = grossSales;
   }

   // return gross sales amount
   public double getGrossSales() { return grossSales; }

   // set commission rate
   public void setCommissionRate(double commissionRate) {
      if (commissionRate <= 0.0 || commissionRate >= 1.0) // validate
         throw new IllegalArgumentException(
            "Commission rate must be > 0.0 and < 1.0");

      this.commissionRate = commissionRate;
   }

   // return commission rate
   public double getCommissionRate() { return commissionRate; }

   // calculate earnings; override abstract method earnings in Employee
   @Override
   public double earnings() {
      return getCommissionRate() * getGrossSales();
   }

   // return String representation of CommissionEmployee object
   @Override
   public String toString() {
      return String.format("%s: %s%n%s: $%,.2f; %s: %.2f",
         "commission employee", super.toString(),
         "gross sales", getGrossSales(),
         "commission rate", getCommissionRate());
   }
}
```

图 10.7 | CommissionEmployee 类扩展 Employee。（第 2 部分，共 2 部分。）

### 10.5.5 间接具体子类 BasePlusCommissionEmployee

类 BasePlusCommissionEmployee（图 10.8）扩展类 CommissionEmployee（第 4 行），因此是类 Employee 的间接子类。类 BasePlusCommissionEmployee 有一个构造函数（第 8–19 行），它接收名、姓、社会安全号码、销售额、佣金率和基本工资。然后它将除基本工资外的所有这些参数传递给 CommissionEmployee 构造函数（第 11–12 行）以初始化超类实例变量。BasePlusCommissionEmployee 还包含一个 set 方法（第 22–28 行）用于向实例变量 baseSalary 赋予新值，以及一个 get 方法（第 31 行）用于返回 baseSalary 的值。方法 earnings（第 34–35 行）计算 BasePlusCommissionEmployee 的收入。方法 earnings 中的第 35 行调用超类 CommissionEmployee 的 earnings 方法来计算员工收入中基于佣金的部分——这是另一个代码复用的好示例。BasePlusCommissionEmployee 的 toString 方法（第 38–43 行）创建一个 BasePlusCommissionEmployee 的 String 表示，其中包含 "base-salaried,"，后跟通过调用超类 CommissionEmployee 的 toString 方法（第 41 行）获得的 String，然后是基本工资。结果是一个以 "base-salaried commission employee" 开头，后跟 BasePlusCommissionEmployee 其余信息的 String。请回想，CommissionEmployee 的 toString 通过调用其超类（即 Employee）的 toString 方法来获取员工的名、姓和社会安全号码——又一个代码复用示例。BasePlusCommissionEmployee 的 toString 方法发起一个跨越 Employee 层次结构所有三个级别的方法调用链。

