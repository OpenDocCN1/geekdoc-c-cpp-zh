

t3: 小时和分钟已指定；秒已默认
21:34:00
9:34:00 PM
t4: 小时、分钟和秒均已指定
12:25:42
12:25:42 PM
t5: Time2 对象 t4 已指定
12:25:42
12:25:42 PM
初始化 t6 时出错：小时必须为 0-23

图 8.6 | 用于初始化 Time2 对象的重载构造函数。（第 3 部分，共 3 部分。）

## 8.6 默认构造函数和无参数构造函数

每个类必须至少有一个构造函数。如果在类的声明中未提供任何构造函数，编译器会在调用时创建一个不接受参数的默认构造函数。默认构造函数将实例变量初始化为其声明中指定的初始值或其默认值（原始数值类型为零，布尔值为 false，引用为 null）。在第 9.4.1 节中，您将了解默认构造函数还执行另一项任务。

如果您的类声明了构造函数，编译器将不会创建默认构造函数。在这种情况下，如果需要默认初始化，则必须声明一个无参数构造函数。与默认构造函数一样，无参数构造函数使用空括号调用。Time2 无参数构造函数（图 8.5 的第 12–15 行）通过向三参数构造函数传递每个参数的 0 来显式初始化 Time2 对象。由于 0 是 int 实例变量的默认值，本示例中的无参数构造函数实际上可以声明为空函数体。在这种情况下，调用无参数构造函数时，每个实例变量都将接收其默认值。如果省略无参数构造函数，该类的客户端将无法使用表达式 new Time2() 创建 Time2 对象。

**常见编程错误 8.5**
如果程序尝试向类的构造函数传递错误数量或类型的参数来初始化类的对象，则会发生编译错误。

**错误预防提示 8.2**
请确保在构造函数定义中不包含返回类型。Java 允许类中的其他方法（除了构造函数）与类同名并指定返回类型。此类方法不是构造函数，在实例化类的对象时不会被调用。

## 8.7 关于 Set 和 Get 方法的说明

如您所知，类的私有字段只能由其方法操作。典型的操作可能是通过方法 computeInterest 调整客户的银行余额（例如，类 BankAccount 的私有实例变量）。类通常提供公共方法，以允许类的客户端设置（即赋值）或获取（即获取值）私有实例变量。

### Set 和 Get 方法与公共实例数据

乍一看，提供 set 和 get 功能似乎本质上与将实例变量设为公共相同。这是使 Java 在软件工程中如此受欢迎的微妙之处之一。公共实例变量可以被任何持有包含该变量的对象引用的方法读取或写入。如果实例变量声明为私有，公共 get 方法当然允许其他方法访问它，但 get 方法可以控制客户端如何访问它。例如，get 方法可以控制其返回的数据格式，从而保护客户端代码免受实际数据表示的影响。公共 set 方法可以——并且应该——仔细审查修改变量值的尝试，并在必要时抛出异常。例如，尝试将月份中的天数设置为 37 会被拒绝，尝试将人的体重设置为负值会被拒绝，等等。因此，尽管 set 和 get 方法提供对私有数据的访问，但访问受方法实现的限制。这有助于促进良好的软件工程。

### Set 方法中的有效性检查

仅仅因为实例变量声明为私有，数据完整性的好处并不会自动实现——您必须提供有效性检查。Java 使您能够以便捷的方式设计更好的程序。类的 set 方法可以返回值，指示已尝试向类的对象分配无效数据。类的客户端可以测试 set 方法的返回值，以确定客户端修改对象的尝试是否成功并采取适当措施。但是，通常 set 方法具有 void 返回类型，并使用异常处理来指示尝试分配无效数据。我们将在第 11 章中详细讨论异常处理。

![](img/7bdfb16b216e105fe58410de9f72b932_364_0.png)

![](img/7bdfb16b216e105fe58410de9f72b932_364_1.png)

### 谓词方法

访问器方法的另一个常见用途是测试条件是否为真或假——此类方法通常称为谓词方法。示例是类 ArrayList 的 isEmpty 方法，如果 ArrayList 为空，则返回 true。程序可能在尝试从 ArrayList 读取另一项之前测试 isEmpty。

## 8.8 组合

类可以将其他类的对象引用作为成员。这称为组合，有时也称为 has-a 关系。例如，AlarmClock 对象需要知道当前时间以及它应该响铃的时间，因此在 AlarmClock 对象中包含两个 Time 对象引用是合理的。

### 类 Date

此组合示例包含类 Date（图 8.7）、Employee（图 8.8）和 EmployeeTest（图 8.9）。类 Date（图 8.7）声明实例变量 month、day 和 year（第 6–8 行）以表示日期。构造函数接收三个 int 参数。第 17 行调用实用方法 checkMonth（第 26–32 行）来验证月份——如果值超出范围，该方法会抛出异常。第 15 行假设 year 的值正确且不进行验证。第 19 行调用实用方法 checkDay（第 35–48 行）以基于当前月份和年份验证天数。第 38 行根据特定月份的天数确定天数是否正确。如果天数不正确，第 42–43 行确定月份是否为二月、天数是否为 29 且年份是否为闰年。如果天数仍然无效，该方法会抛出异常。构造函数中的第 21–22 行将 this 引用作为 String 输出。由于 this 是对当前 Date 对象的引用，因此会隐式调用对象的 toString 方法（第 51–54 行）以获取对象的 String 表示。

```
// Fig. 8.7: Date.java
// Date class declaration.
public class Date
{
   private int month; // 1-12
   private int day; // 1-31 based on month
   private int year; // any year

   private static final int[] daysPerMonth = // days in each month
      { 0, 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31 };

   // constructor: call checkMonth to confirm proper value for month;
   // call checkDay to confirm proper value for day
   public Date( int theMonth, int theDay, int theYear )
   {
      month = checkMonth( theMonth ); // validate month
      year = theYear; // could validate year
      day = checkDay( theDay ); // validate day

      System.out.printf(
         "Date object constructor for date %s\n", this );
   } // end Date constructor

   // utility method to confirm proper month value
   private int checkMonth( int testMonth )
   {
      if ( testMonth > 0 && testMonth <= 12 ) // validate month
         return testMonth;
      else // month is invalid
         throw new IllegalArgumentException( "month must be 1-12" );
   } // end method checkMonth

   // utility method to confirm proper day value based on month and year
   private int checkDay( int testDay )
   {
      // check if day in range for month
      if ( testDay > 0 && testDay <= daysPerMonth[ month ] )
         return testDay;

      // check for leap year
      if ( month == 2 && testDay == 29 && ( year % 400 == 0 ||
         ( year % 4 == 0 && year % 100 != 0 ) ) )
         return testDay;

      throw new IllegalArgumentException(
         "day out-of-range for the specified month and year" );
   } // end method checkDay

   // return a String of the form month/day/year
   public String toString()
   {
      return String.format( "%d/%d/%d", month, day, year );
   } // end method toString
} // end class Date
```

![](img/7bdfb16b216e105fe58410de9f72b932_366_0.png)

类 Employee（图 8.8）具有实例变量 firstName、lastName、birthDate 和 hireDate。成员 firstName 和 lastName（第 6–7 行）是 String 对象的引用。成员 birthDate 和 hireDate（第 8–9 行）是 Date 对象的引用。这表明类可以将其他类的对象引用作为实例变量。Employee 构造函数（第 12–19 行）接受四个参数——first、last、dateOfBirth 和 dateOfHire。参数表示的对象被分配给 Employee 对象的实例变量。当调用类 Employee 的 toString 方法时，它将返回一个包含员工姓名和两个 Date 对象的 String 表示的 String。这些 String 中的每一个都通过隐式调用 Date 类的 toString 方法获得。

```
// Fig. 8.8: Employee.java
// Employee class with references to other objects.

public class Employee
{
   private String firstName;
   private String lastName;
   private Date birthDate;
   private Date hireDate;
