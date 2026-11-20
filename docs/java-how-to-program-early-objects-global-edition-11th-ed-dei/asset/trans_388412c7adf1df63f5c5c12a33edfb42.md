

// get department
public String getDepartment() {
   return department;
}

// return Employee's first and last name combined
public String getName() {
   return String.format("%s %s", getFirstName(), getLastName());
}

// return a String containing the Employee's information
@Override
public String toString() {
   return String.format("%-8s %-8s %8.2f %s",
      getFirstName(), getLastName(), getSalary(), getDepartment());
}
}
```

![](img/4280821619cd5e3c795c4b5e26f298e0_776_0.png)

## 17.12.1 创建和显示 List<Employee>

类 ProcessingEmployees（图 17.14–17.21）被分割为多个图表，以便我们可以将示例中 lambda 和流操作的讨论与相应的代码保持接近。每个图表还包含与该图表中显示的代码对应的程序输出部分。

图 17.14 创建一个 Employee 数组（第 15–22 行）并获取其 List 视图（第 25 行）。第 29 行创建一个 Stream<Employee>，然后使用 Stream 方法 forEach 显示每个 Employee 的字符串表示形式。Stream 方法 forEach 期望其参数为实现 Consumer 函数式接口的对象，该接口表示要对流中每个元素执行的操作——相应的方法接收一个参数并返回 void。绑定的实例方法引用 System.out::println 由编译器转换为一个单参数 lambda，该 lambda 将 lambda 的参数（一个 Employee）传递给 System.out 对象的 println 方法，该方法隐式调用类 Employee 的 toString 方法以获取字符串表示形式。图 17.14 的输出显示了显示每个 Employee 的字符串表示形式的结果（第 19 行）——在此示例中，Stream 方法 forEach 将每个 Employee 传递给 System.out 对象的 println 方法，该方法调用 Employee 的 toString 方法。

```
// Fig. 17.14: ProcessingEmployees.java
// Processing streams of Employee objects.
import java.util.Arrays;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.function.Function;
import java.util.function.Predicate;
```

![](img/4280821619cd5e3c795c4b5e26f298e0_776_1.png)

```
import java.util.stream.Collectors;

public class ProcessingEmployees {
    public static void main(String[] args) {
        // initialize array of Employees
        Employee[] employees = {
            new Employee("Jason", "Red", 5000, "IT"),
            new Employee("Ashley", "Green", 7600, "IT"),
            new Employee("Matthew", "Indigo", 3587.5, "Sales"),
            new Employee("James", "Indigo", 4700.77, "Marketing"),
            new Employee("Luke", "Indigo", 6200, "IT"),
            new Employee("Jason", "Blue", 3200, "Sales"),
            new Employee("Wendy", "Brown", 4236.4, "Marketing")};
        // get List view of the Employees
        List<Employee> list = Arrays.asList(employees);
        // display all Employees
        System.out.println("Complete Employee list:");
        list.stream().forEach(System.out::println);
    }
}
```

Complete Employee list:
Jason Red 5000.00 IT
Ashley Green 7600.00 IT
Matthew Indigo 3587.5 IT
James Indigo 4700.77 Marketing
Luke Indigo 6200.00 IT
Jason Blue 3200.00 Sales
Wendy Brown 4236.40 Marketing

## 图 17.14 | 处理 Employee 对象的流。（第 2 部分，共 2 部分。）

Java SE 9：使用 List 方法 of 创建不可变 List<Employee>

在图 17.14 中，我们首先创建了一个 Employee 数组（第 15–22 行），然后获取了数组的 List 视图（第 25 行）。回顾第 16 章，在 Java SE 9 中，您可以通过 List 静态方法 of 直接填充不可变 List，如下所示：

```
List<Employee> list = List.of(
new Employee("Jason", "Red", 5000, "IT"),
new Employee("Ashley", "Green", 7600, "IT"),
new Employee("Matthew", "Indigo", 3587.5, "Sales"),
new Employee("James", "Indigo", 4700.77, "Marketing"),
new Employee("Luke", "Indigo", 6200, "IT"),
new Employee("Jason", "Blue", 3200, "Sales"),
new Employee("Wendy", "Brown", 4236.4, "Marketing"));
```

## 17.12.2 筛选指定薪资范围内的 Employee

到目前为止，我们只将 lambda 直接作为参数传递给流方法。图 17.15 演示了将 lambda 存储在变量中以供稍后使用。第 32–33 行声明一个函数式接口类型 Predicate<Employee> 的变量，并使用一个返回布尔值（Predicate 所要求）的单参数 lambda 对其进行初始化。如果 Employee 的薪资在 4000 到 6000 的范围内，则该 lambda 返回 true。我们在第 40 行和第 47 行使用存储的 lambda 来筛选 Employee。

```
31 // Predicate that returns true for salaries in the range $4000-$6000
32 Predicate<Employee> fourToSixThousand =
33 e -> (e.getSalary() >= 4000 && e.getSalary() <= 6000);
34
35 // Display Employees with salaries in the range $4000-$6000
36 // sorted into ascending order by salary
37 System.out.printf(
38 "%nEmployees earning $4000-$6000 per month sorted by salary:%n");
39 list.stream() // get a Stream<Employee>
40 .filter(fourToSixThousand)
41 .sorted(Comparator.comparing(Employee::getSalary))
42 .forEach(System.out::println);
43
44 // Display first Employee with salary in the range $4000-$6000
45 System.out.printf("%nFirst employee who earns $4000-$6000:%n%s%n",
46 list.stream()
47 .filter(fourToSixThousand)
48 .findFirst());
49
50 }
```

![](img/4280821619cd5e3c795c4b5e26f298e0_778_0.png)

图 17.15 | 筛选薪资在 $4000–$6000 范围内的 Employee。

第 39–42 行的流管道执行以下任务：

- 第 39 行创建一个 Stream<Employee>。
- 第 40 行使用名为 fourToSixThousand 的 Predicate 筛选流。
- 第 41 行按薪资对流中剩余的 Employee 进行排序。要创建薪资 Comparator，我们使用 Comparator 接口的静态方法 comparing，该方法接收一个对其参数执行任务并返回结果的 Function。未绑定的实例方法引用 Employee::getSalary 由编译器转换为一个单参数 lambda，该 lambda 在其 Employee 参数上调用 getSalary。方法 comparing 返回的 Comparator 在两个 Employee 对象上各调用一次其 Function 参数，然后如果第一个 Employee 的薪资小于第二个，则返回负值；如果相等，则返回 0；如果第一个 Employee 的薪资大于第二个，则返回正值。Stream 方法 sorted 使用这些值对 Employee 进行排序。
- 最后，第 42 行执行终端 forEach 操作，处理流管道并输出按薪资排序的 Employee。

## 短路流管道处理

在第 5.9 节中，您学习了使用逻辑 AND（&&）和逻辑 OR（||）运算符进行短路求值。惰性求值的一个良好性能特性是能够执行短路求值——即，一旦所需结果可用，即停止处理流管道。图 17.15 第 48 行演示了 Stream 方法 findFirst——一种短路终端操作，它处理流管道，并在找到流中间操作的第一个对象后立即终止处理。基于原始 Employee 列表，第 46–49 行的流管道

```
list.stream()
    .filter(fourToSixThousand)
    .findFirst()
    .get();
```

该管道筛选薪资在 $4000–$6000 范围内的 Employee，过程如下：

- Predicate fourToSixThousand 应用于第一个 Employee（Jason Red）。他的薪资（$5000.00）在 $4000–$6000 范围内，因此 Predicate 返回 true，流处理立即终止，仅处理了流中八个对象中的一个。
- 然后，方法 findFirst 返回一个 Optional（在此示例中为 Optional<Employee>），包含找到的对象（如果有）。对 Optional 方法 get（第 49 行）的调用在此示例中返回匹配的 Employee 对象。即使流中包含数百万个 Employee 对象，筛选操作也只会执行到找到匹配项为止。

根据本示例中的 Employee，我们知道此管道至少会找到一个薪资在 4000–6000 范围内的 Employee。因此，我们在未先检查 Optional 是否包含结果的情况下调用了 Optional 方法 get。如果 findFirst 产生一个空 Optional，这将导致 NoSuchElementException。

> **错误预防提示 17.3**
> 对于返回 Optional<T> 的流操作，将结果存储在该类型的变量中，然后在调用 Optional 的 get 方法之前，使用该对象的 isPresent 方法确认存在结果。这可以防止 NoSuchElementException。

方法 findFirst 是几个与搜索相关的终端操作之一。图 17.16 显示了几个类似的 Stream 方法。

| 与搜索相关的终端流操作 |
| :-: |
| findAny | 类似于 findFirst，但根据先前的中间操作查找并返回任何流元素。一旦找到此类元素，即立即终止流管道的处理。通常，findFirst 用于顺序流，而 findAny 用于并行流（第 23.13 节）。 |
| anyMatch | 确定是否有任何流元素匹配指定条件。如果至少有一个流元素匹配，则返回 true，否则返回 false。如果元素匹配，则立即终止流管道的处理。 |

