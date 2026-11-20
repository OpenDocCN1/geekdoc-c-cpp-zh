

你使用哪个对象的 equals 方法不应该重要。因此这里显示的 if 语句返回相同的结果：

```java
if (emp2.equals(emp1))
    System.out.println("These employees are the same.");
else
    System.out.println("These are different employees.");
```

请注意，我说过它不应该重要。每当你重写 equals 方法时，你应该确保比较在两个方向上都有效。然而，粗心的编程有时会导致这样的 equals 方法：a 等于 b，但 b 不等于 a。要小心。

## 重写 equals 方法

你可以重写 equals 方法，以便根据对象的值来比较对象。表面上看，你可能会认为这很容易。你可能会想为 Employee 类这样写 equals 方法：

```java
// warning -- there are several errors in this code!
public boolean equals(Employee emp)
{
    if (this.getLastName().equals(emp.getLastName())
        && this.getFirstName().equals(emp.getFirstName()))
        return true;
    else
        return false;
}
```

这段代码的基本问题——以及编写良好 equals 方法的挑战——在于传递给 equals 方法的参数必须是 Object，而不是 Employee。这意味着 equals 方法必须准备好处理传来的任何东西。例如，有人可能会尝试将 Employee 对象与 Banana 对象进行比较，或者与 null 进行比较。equals 方法必须准备好处理所有可能性。

具体来说，Java API 文档指出，每当你重写 equals 方法时，必须确保 equals 方法满足五个特定条件。以下是直接引用自 API 文档的内容：

- 它是自反的。对于任何非 null 的引用值 x，x.equals(x) 应该返回 true。
- 它是对称的。对于任何非 null 的引用值 x 和 y，当且仅当 y.equals(x) 返回 true 时，x.equals(y) 才应该返回 true。
- 它是传递的。对于任何非 null 的引用值 x、y 和 z，如果 x.equals(y) 返回 true 且 y.equals(z) 返回 true，则 x.equals(z) 应该返回 true。
- 它是一致的。对于任何非 null 的引用值 x 和 y，多次调用 x.equals(y) 应始终返回 true 或始终返回 false，前提是用于对象 equals 比较的信息未被修改。
- 对于任何非 null 的引用值 x，x.equals(null) 应该返回 false。

听起来令人困惑？幸运的是，它没有乍看之下那么复杂。你可以安全地忽略传递规则，因为如果其他规则都正确，这一条会自动满足。一致性规则基本上意味着你返回一致的结果。只要你不在比较中插入 Math.random 调用，就不应该有问题。

以下是创建良好 equals 方法的通用公式（假设参数名为 obj）：

- 1. 测试自反规则。

  使用类似这样的语句：

  ```java
  if (this == obj) {
      return true;
  }
  ```

  换句话说，如果有人足够愚蠢去检查一个对象是否等于它自身，它将返回 true。

- 2. 测试非 null 规则。

  使用类似这样的语句：

  ```java
  if (obj == null)
      return false;
  ```

  null 不等于任何东西。

- 3. 测试 obj 是否与 this 具有相同的类型。

  你可以使用 getClass 方法来做到这一点，如下所示：

  ```java
  if (this.getClass() != obj.getClass())
      return false;
  ```

  如果两个对象类型不同，它们不可能相同。（起初可能不明显，但此测试是满足对称性规则所必需的——即如果 x 等于 y，y 也必须等于 x。）

- 4. 将 obj 转换为你的类的变量；然后比较你希望基于其返回值的字段，并返回结果。

以下是一个示例：

```java
Employee emp = (Employee) obj;
return this.lastName.equals(emp.getLastName())
        && this.firstName.equals(emp.getFirstName());
```

请注意，String 值的字段比较使用 equals 方法而不是 ==。这是因为你不能信任 == 来比较字符串。如果你需要比较基本类型，可以使用 ==。但你应该使用 equals 来比较字符串和任何其他引用类型。

综合起来，清单 6-1 显示了一个使用构造良好的 equals 方法来比较两个 Employee 对象的程序。

## 清单 6-1：比较对象

```java
public class TestEquality2
{
    public static void main(String[] args)
    {
        Employee emp1 = new Employee(
                "Martinez", "Anthony");
        Employee emp2 = new Employee(
                "Martinez", "Anthony");
        if (emp1.equals(emp2))
        {
            System.out.println(
                    "These employees are the same.");
        }
        else
        {
            System.out.println(
                    "These are different employees.");
        }
    }
}

class Employee
{
    private String lastName;
    private String firstName;

    public Employee(String lastName, String firstName)
    {
        this.lastName = lastName;
        this.firstName = firstName;
    }

    public String getLastName()
    {
        return this.lastName;
    }
```

## 清单 6-1（续）

```java
public String getFirstName()
{
    return this.firstName;
}

public boolean equals(Object obj)
{
    // an object must equal itself
    if (this == obj)
        return true;

    // no object equals null
    if (obj == null)
        return false;

    // objects of different types are never equal
    if (this.getClass() != obj.getClass())
        return false;

    // cast to an Employee, then compare the fields
    Employee emp = (Employee) obj;
    return this.lastName.equals(emp.getLastName()) &&
        this.firstName.equals(emp.getFirstName());
}
```

以下是此清单中值得注意的几点：

- 5. 创建名为 Anthony Martinez 的 Employee 对象。
- 7. 创建另一个名为 Anthony Martinez 的 Employee 对象。
- 9. 使用 equals 方法比较两个 Employee 对象。
- 18. Employee 类。
- 39. 重写的 equals 方法。
- 42. 如果比较的是同一对象实例，则返回 true。这满足第一个相等性测试：对象必须始终等于它自身。
- 46. 如果被比较的对象是 null，则返回 false。这满足最后一个相等性测试：没有任何东西等于 null。
- 50. 如果被比较的对象不是正确的类型，则返回 false。这有助于确保对称性测试：如果 x 等于 y，y 必须等于 x。
- 54. 通过其他测试后，你可以假设正在比较两个不同的 Employee 对象，因此下一步是将另一个对象转换为 Employee。
- 55. 将另一个对象转换为 Employee 后，比较两个字段（LastName 和 firstName），并返回复合比较的结果。

## clone 方法

克隆是指创建对象的精确副本的过程。不幸的是，在 Java 等面向对象语言中，这个过程被证明是一项相当困难的任务。你可能会认为克隆像这样简单：

```java
Employee emp1 = new Employee("Stewart", "Martha");
Employee emp2 = emp1;
```

然而，这段代码根本没有复制 Employee 对象。相反，你现在有两个引用同一对象的变量，这通常不是你想要的。假设你执行以下语句：

```java
emp1.setLastName("Washington");
emp2.setLastName("Graham");
String lastName = emp1.getLastName();
```

这些语句执行后，lastName 返回 Washington 还是 Graham？正确答案是 Graham，因为 emp1 和 emp2 都引用同一个 Employee 对象。

相比之下，克隆是一个全新的对象，具有与原始对象相同的值。通常你可以使用类似这样的代码手动创建克隆：

```java
Employee emp1 = new Employee("Stewart", "Martha");
Employee emp2 = new Employee();
emp2.setLastName(emp1.getLastName());
emp2.setFirstName(emp1.getFirstName());
emp2.setSalary(emp1.getSalary());
```

这里创建了一个新的 Employee 对象，并将其字段设置为与原始对象相同的值。

Java 提供了一种更优雅的方式来创建对象副本：clone 方法，由于它从 Object 类继承，因此可用于所有类。然而，如你在接下来的章节中将发现的那样，clone 方法可能难以创建和使用。出于这个原因，你只应为那些你认为真正能从克隆中受益的类实现它。

## 实现 clone 方法

clone 方法由 Object 类定义，因此可用于所有 Java 类，但在 Object 类中 clone 被声明为 protected 访问。结果是，给定类的 clone 方法仅在该类内可用。如果你希望其他对象能够克隆一个对象，你必须重写 clone 方法并将其设为 public 访问。

