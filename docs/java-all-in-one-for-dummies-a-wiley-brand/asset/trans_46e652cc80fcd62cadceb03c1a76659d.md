

请注意，Object 类定义的 clone 方法返回 Object 类型。这完全合理，因为 Object 类不知道你将在其中重写 clone 方法的类的类型。返回 Object 的一个不便副作用是，每当你为重写了 clone 的类调用 clone 方法时，都必须将结果强制转换为所需的对象类型。

清单 6-2 给出了一个克隆 Employee 对象的简单程序示例。简而言之，该程序重写了 Employee 类的 clone 方法。它创建一个 Employee 对象，对其进行克隆，更改原始 Employee 对象的名称，并将两个对象都打印到控制台。

## 清单 6-2：克隆示例

```
public class CloneTest
{
   public static void main(String[] args)
   {
      Employee empl = new Employee(
         "Martinez", "Anthony");
      empl.setSalary(40000.0);
      Employee emp2 = (Employee) empl.clone();
      empl.setLastName("Smith");
      System.out.print(empl);
      System.out.print(emp2);
   }
}
class Employee
{
   private String lastName;
   private String firstName;
   private Double salary;

   public Employee(String lastName, String firstName)
   {
      this.lastName = lastName;
      this.firstName = firstName;
   }

   public String getLastName()
   {
      return this.lastName;
   }

   public void setLastName(String lastName)
   {
      this.lastName = lastName;
   }

   public String getFirstName()
   {
      return this.firstName;
   }

   public void setFirstName(String firstName)
   {
      this.firstName = firstName;
   }

   public Double getSalary()
   {
      return this.salary;
   }

   public void setSalary(Double salary)
   {
      this.salary = salary;
   }

   public Object clone()
   {
      Employee emp;
      emp = new Employee(
          this.lastName, this.firstName);
      emp.setSalary(this.salary);
      return emp;
   }

   public String toString()
   {
      return this.getClass().getName() + "["
          + this.firstName + " "
          + this.lastName + ", "
          + this.salary + "]";
   }
}
```

运行此程序时，控制台上会出现以下行：

```
Employee[Anthony Smith, 40000.0]
Employee[Anthony Martinez, 40000.0]
```

如你所见，第二个 Employee 对象的名称已成功更改，而没有影响第一个 Employee 对象的名称。

以下段落将引导你关注此程序的一些亮点：

- 5 为名为 Anthony Martinez 的员工创建第一个 Employee 对象。
- 7 设置 Martinez 先生的薪水。
- 8 为 Martinez 先生创建 `Employee` 对象的克隆。请注意，返回值必须强制转换为 `Employee`，因为 `clone` 方法的返回值是 `Object`。
- 9 更改第二个 `Employee` 对象的姓氏。
- 10 打印第一个 `Employee` 对象。
- 11 打印第二个 `Employee` 对象。
- 15 `Employee` 类。该类定义私有字段来存储姓氏、名字和薪水，以及每个字段的 getter 和 setter 方法。
- 57 重写 `clone` 方法。请注意，其返回类型是 `Object`，而不是 `Employee`。
- 60 使用当前对象的姓氏和名字创建一个新的 `Employee` 对象。
- 62 将新员工的薪水设置为当前对象的薪水。
- 63 返回克隆的 `Employee` 对象。

## 使用 clone 创建浅拷贝

在前面的示例中，`clone` 方法手动创建原始对象的副本并返回它。在许多情况下，这是创建克隆的最简单方法。但是，如果你的类有一百个或更多需要复制的字段怎么办？忘记复制其中一个字段的可能性很高，如果你稍后向类中添加字段，可能会忘记修改 `clone` 方法以包含新字段。

幸运的是，你可以通过在自己的 `clone` 方法中直接使用 `Object` 类的 `clone` 方法来解决这个问题。`Object` 类的 `clone` 方法可以自动创建你对象的副本，其中包含所有原始类型字段（例如 `int` 和 `double`）的副本，以及不可变引用类型（尤其是字符串）的副本。因此，如果你类中的所有字段都是原始类型或字符串，你可以使用 `Object` 类提供的 `clone` 方法来克隆你的类。

![](img/a7a3ea72276c112c1453bb006c12f3e8_335_0.png)

这种复制被称为 *浅拷贝*，原因将在下一节中解释。

要从自己的 `clone` 方法中调用 `clone` 方法，只需指定 `super.clone()`。但是，在此之前，你必须做两件事：

- 声明类支持 `Cloneable` 接口。`Cloneable` 接口是一个标记接口，不提供任何方法。它只是将类标记为适合克隆。
- 将对 `super.clone()` 的调用包含在捕获异常 `CloneNotSupportedException` 的 `try/catch` 语句中。如果你尝试在未实现 Cloneable 接口的类上调用 `clone`，则会抛出此异常。只要你实现了 Cloneable，此异常就永远不会发生，但因为 CloneNotSupportedException 是受检异常，你必须捕获它。

以下是一个使用 super.clone() 来克隆自身的 Employee 类及其 clone 方法的示例：

```
class Employee implements Cloneable
{
    // Fields and methods omitted...

    public Object clone()
    {
        Employee emp;

        try
        {
            emp = (Employee) super.clone();
        }
        catch (CloneNotSupportedException e)
        {
            return null; // will never happen
        }

        return emp;
    }
}
```

请注意，此方法不需要知道 Employee 类中声明的任何字段。但是，此 clone 方法仅适用于其字段全部为原始类型或不可变对象（例如字符串）的类。

## 创建深拷贝

类中的某些字段实际上是其他对象，这并不罕见。例如，Employee 类可能有一个 Address 类型的字段，用于存储每个员工的地址：

```
class Employee
{
    public Address address;

    // other fields and methods omitted
}
```

如果是这种情况，super.clone() 方法不会对对象进行完整副本。克隆对象不会获得 address 字段的克隆。相反，它持有与原始对象相同的 address 对象的引用。

要解决这个问题，你必须对 Employee 对象进行深拷贝。深拷贝是指主对象中的任何子对象也被克隆的克隆。要完成此操作，clone 方法重写首先调用 super.clone() 来创建对象的浅拷贝。然后，它调用主对象包含的每个子对象的 clone 方法来创建这些对象的克隆。（当然，为了使深拷贝有效，这些对象也必须支持 clone 方法。）

清单 6-3 显示了一个示例。在这里，Employee 类包含一个名为 address 的公共字段，其中保存 Address 类的一个实例。如你所见，Employee 类的 clone 方法创建 Employee 对象的浅拷贝，然后将副本的 address 字段设置为原始对象 address 字段的副本。为了使此示例正常工作，Address 类也重写了 clone 方法。其 clone 方法调用 super.clone() 来创建 Address 对象的浅拷贝。

## 清单 6-3：创建深拷贝

```
public class CloneTest2
{
   public static void main(String[] args)
   {
      Employee e1 = new Employee("Martinez", "Anthony");
      e1.setSalary(40000.0);
      e1.address = new Address(
      "1300 N. First Street",
      "Fresno", "CA", "93702");
      Employee e2 = (Employee) e1.clone();
      System.out.println(
      "***** after cloning *****\n");
      printEmployee(e1);
      printEmployee(e2);
      e2.setLastName("Smith");
      e2.address = new Address(
      "2503 N. 6th Street",
      "Fresno", "CA", "93722");
      System.out.println(
      "***** after changing e2 *****\n");
      printEmployee(e1);
      printEmployee(e2);
   }

   private static void printEmployee(Employee e)
   {
      System.out.println(e.getFirstName()
      + " " + e.getLastName());
      System.out.println(e.address.getAddress());
   }
}
```

