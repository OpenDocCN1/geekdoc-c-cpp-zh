

将实例变量 firstName 和 lastName 的名称改为 first 和 last，那么我们就必须对所有子类直接引用超类实例变量 firstName 和 lastName 的地方都进行此类更改。这样的类被称为脆弱或易碎，因为超类中的小改动可能会“破坏”子类实现。你应该能够在仍为子类提供相同服务的同时更改超类实现。当然，如果超类服务发生变化，我们必须重新实现我们的子类。第三个问题是，类的受保护成员对与包含受保护成员的类位于同一包中的所有类都可见。这并不总是可取的。

### 软件工程观察 9.7
当子类应仅向其子类和同一包中的其他类提供方法，而不向其他客户端提供时，请使用 protected 访问修饰符。

### 软件工程观察 9.8
将超类实例变量声明为 private（而非 protected）可使这些实例变量的超类实现发生变化而不影响子类实现。

### 错误预防提示 9.2
避免使用受保护的实例变量。相反，应包含访问私有实例变量的非私有方法。这有助于确保类的对象保持一致的状态。

## 9.4.5 使用私有实例变量的 CommissionEmployee-BasePlusCommissionEmployee 继承层次结构

让我们再次审视我们的层次结构，这次采用良好的软件工程实践。

### CommissionEmployee 类

CommissionEmployee 类（图 9.10）将实例变量 firstName、lastName、socialSecurityNumber、grossSales 和 commissionRate 声明为私有（第 5-9 行），并提供公共方法 getFirstName、getLastName、getSocialSecurityNumber、setGrossSales、getGrossSales、setCommissionRate、getCommissionRate、earnings 和 toString 来操作这些值。方法 earnings（第 70-72 行）和 toString（第 75-82 行）使用该类的 get 方法来获取其实例变量的值。如果我们决定更改实例变量的名称，earnings 和 toString 的声明将不需要修改——只有直接操作实例变量的 get 和 set 方法的方法体才需要更改。这些变化仅发生在超类中——无需对子类进行任何更改。像这样将变化的影响本地化是一种良好的软件工程实践。

```java
// Fig. 9.10: CommissionEmployee.java
// CommissionEmployee class uses methods to manipulate its
// private instance variables.
```

图 9.10 | CommissionEmployee 类使用方法来操作其私有实例变量。（第 1 部分，共 3 部分。）

```java
public class CommissionEmployee {
    private final String firstName;
    private final String lastName;
    private final String socialSecurityNumber;
    private double grossSales; // gross weekly sales
    private double commissionRate; // commission percentage

    // five-argument constructor
    public CommissionEmployee(String firstName, String lastName,
        String socialSecurityNumber, double grossSales,
        double commissionRate) {
        // implicit call to Object constructor occurs here

        // if grossSales is invalid throw exception
        if (grossSales < 0.0) {
            throw new IllegalArgumentException("Gross sales must be >= 0.0");
        }

        // if commissionRate is invalid throw exception
        if ((commissionRate < 0.0) || (commissionRate > 1.0)) {
            throw new IllegalArgumentException(
                "Commission rate must be > 0.0 and < 1.0");
        }

        this.firstName = firstName;
        this.lastName = lastName;
        this.socialSecurityNumber = socialSecurityNumber;
        this.grossSales = grossSales;
        this.commissionRate = commissionRate;
    }

    // return first name
    public String getFirstName() { return firstName; }

    // return last name
    public String getLastName() { return lastName; }

    // return social security number
    public String getSocialSecurityNumber() { return socialSecurityNumber; }

    // set gross sales amount
    public void setGrossSales(double grossSales) {
        if (grossSales < 0.0) {
            throw new IllegalArgumentException("Gross sales must be >= 0.0");
        }

        this.grossSales = grossSales;
    }

    // return gross sales amount
    public double getGrossSales() { return grossSales; }
}
```

图 9.10 | CommissionEmployee 类使用方法来操作其私有实例变量。（第 2 部分，共 3 部分。）

```java
// set commission rate
public void setCommissionRate(double commissionRate) {
    if (commissionRate < 0.0 || commissionRate >= 1.0) {
        throw new IllegalArgumentException(
            "Commission rate must be > 0.0 and < 1.0");
    }

    this.commissionRate = commissionRate;
}

// return commission rate
public double getCommissionRate() { return commissionRate; }

// calculate earnings
public double earnings() {
    return getCommissionRate() * getGrossSales();
}

// return String representation of CommissionEmployee object
@Override
public String toString() {
    return String.format("%s: %s%n%s: %n%s: %.2f",
        "commission employee", getFirstName(), getLastName(),
        "social security number", getSocialSecurityNumber(),
        "gross sales", getGrossSales(),
        "commission rate", getCommissionRate());
}
```

图 9.10 | CommissionEmployee 类使用方法来操作其私有实例变量。（第 3 部分，共 3 部分。）

### BasePlusCommissionEmployee 类

子类 BasePlusCommissionEmployee（图 9.11）继承 CommissionEmployee 的非私有方法，并可以通过这些方法以受控方式访问私有超类成员。类 BasePlusCommissionEmployee 有几处变化使其区别于图 9.9。方法 earnings（图 9.11 的第 36-37 行）和 toString（第 40-44 行）均调用方法 getBaseSalary 来获取基本工资值，而不是直接访问 baseSalary。如果我们决定重命名实例变量 baseSalary，则只有方法 setBaseSalary 和 getBaseSalary 的方法体才需要更改。

```java
// Fig. 9.11: BasePlusCommissionEmployee.java
// BasePlusCommissionEmployee class inherits from CommissionEmployee
// and accesses the superclass's private data via inherited
// public methods.
public class BasePlusCommissionEmployee extends CommissionEmployee {
   private double baseSalary; // base salary per week
```

图 9.11 | BasePlusCommissionEmployee 类从 CommissionEmployee 继承，并通过继承的公共方法访问超类的私有数据。（第 1 部分，共 2 部分。）

```java
// six-argument constructor
public BasePlusCommissionEmployee(String firstName, String lastName,
   String socialSecurityNumber, double grossSales,
   double commissionRate, double baseSalary) {
   super(firstName, lastName, socialSecurityNumber,
      grossSales, commissionRate);

   // if baseSalary is invalid throw exception
   if (baseSalary < 0.0) {
      throw new IllegalArgumentException("Base salary must be >= 0.0");
   }

   this.baseSalary = baseSalary;
}

// set base salary
public void setBaseSalary(double baseSalary) {
   if (baseSalary < 0.0) {
      throw new IllegalArgumentException("Base salary must be >= 0.0");
   }

   this.baseSalary = baseSalary;
}

// return base salary
public double getBaseSalary() { return baseSalary; }

// calculate earnings
@Override
public double earnings() { return getBaseSalary() + super.earnings(); }

// return String representation of BasePlusCommissionEmployee
@Override
public String toString() {
   return String.format("%s %s%n%s: %.2f", "base-salaried",
      super.toString(), "base salary", getBaseSalary());
}
}
```

图 9.11 | BasePlusCommissionEmployee 类从 CommissionEmployee 继承，并通过继承的公共方法访问超类的私有数据。（第 2 部分，共 2 部分）

### BasePlusCommissionEmployee 类的 earnings 方法

方法 earnings（第 36-37 行）重写了类 CommissionEmployee 的 earnings 方法（图 9.10，第 70-72 行），以计算有基本工资的佣金雇员的收入。新版本通过调用 CommissionEmployee 的 earnings 方法并使用 super.earnings()（图 9.11 的第 37 行）来指定仅基于佣金的收入部分，然后将基本工资添加到该值以计算总收入。请注意从子类调用被重写的超类方法所使用的语法——在超类方法名称之前放置关键字 super 和一个点（.）。这种方法调用是一种良好的软件工程实践——如果一个方法执行另一个方法所需的全部或部分操作，请调用该方法而不是重复其代码。通过让 BasePlusCom-

