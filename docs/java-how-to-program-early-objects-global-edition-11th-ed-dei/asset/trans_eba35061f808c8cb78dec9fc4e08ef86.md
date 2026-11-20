

| allMatch | 确定流中的所有元素是否匹配指定条件。如果匹配则返回 true，否则返回 false。如果任何元素不匹配，则立即终止流管道的处理。 |
|---|---|

图 17.16 | 与搜索相关的终端流操作。（第 2 部分，共 2 部分。）

## 17.12.3 按多个字段对员工进行排序

图 17.17 展示了如何使用流按多个字段对对象进行排序。在此示例中，我们按姓氏对员工进行排序，然后，对于姓氏相同的员工，我们还按名字对他们进行排序。为此，我们首先创建两个函数，每个函数接收一个员工并返回一个字符串：

- byFirstName（第 52 行）被分配了 Employee 实例方法 getFirstName 的方法引用。
- byLastName（第 53 行）被分配了 Employee 实例方法 getLastName 的方法引用

接下来，我们使用这些函数创建一个比较器（lastThenFirst；第 56–57 行），它首先按姓氏比较两个员工，然后按名字比较它们。我们使用 Comparator 方法 comparing 来创建一个比较器，该比较器在员工上调用函数 byLastName 以获取其姓氏。在得到的比较器上，我们调用 Comparator 方法 thenComparing 来创建一个组合比较器，该比较器首先按姓氏比较员工，如果姓氏相等，则按名字比较它们。第 62–64 行使用这个新的 lastThenFirst 比较器按升序对员工进行排序，然后显示结果。我们在第 69–71 行重用该比较器，但调用其 reversed 方法以指示员工应按姓氏然后名字降序排列。第 52–57 行可以更简洁地表示为：

```
Comparator<Employee> lastThenFirst =
Comparator.comparing(Employee::getLastName)
.thenComparing(Employee::getFirstName);
```

```
51 // Functions for getting first and last names from an Employee
52 Function<Employee, String> byFirstName = Employee::getFirstName;
53 Function<Employee, String> byLastName = Employee::getLastName;
54
55 // Comparator for comparing Employees by first name then last name
56 Comparator<Employee> lastThenFirst =
57 Comparator.comparing(byLastName).thenComparing(byFirstName);
58
59 // Sort employees by last name, then first name
60 System.out.printf(
61 "%nEmployees in ascending order by last name then first:%n");
62 list.sort(
63 .sorted(lastThenFirst)
64 .forEach(System.out::println);
```

```
// sort employees in descending order by last name, then first name
System.out.printf(
    "%nEmployees in descending order by last name then first:%n");
list.stream()
    .sorted(lastThenFirst.reversed())
    .forEach(System.out::println);
```

```
Employees in ascending order by last name then first:
Jason Blue 3200.00 Sales
Wendy Brown 4236.40 Marketing
Ashley Green 7600.00 IT
James Indigo 4700.77 Marketing
Luke Indigo 6200.00 IT
Matthew Indigo 3587.50 Sales
Jason Red 5000.00 IT

Employees in descending order by last name then first:
Jason Red 5000.00 IT
Matthew Indigo 3587.50 Sales
Luke Indigo 6200.00 IT
James Indigo 4700.77 Marketing
Ashley Green 7600.00 IT
Wendy Brown 4236.40 Marketing
Jason Blue 3200.00 Sales
```

图 17.17 | 按姓氏然后名字对员工进行排序。（第 2 部分，共 2 部分。）

## 旁注：组合 Lambda 表达式

java.util.function 包中的许多函数式接口提供默认方法，使您能够组合功能。例如，考虑接口 IntPredicate，它包含三个默认方法：

- and—对其调用的 IntPredicate 与作为参数接收的 IntPredicate 执行带短路求值的逻辑 AND。
- negate—反转其调用的 IntPredicate 的布尔值。
- or—对其调用的 IntPredicate 与作为参数接收的 IntPredicate 执行带短路求值的逻辑 OR。

您可以使用这些方法和 IntPredicate 对象来组合更复杂的条件。例如，考虑以下两个分别用 Lambda 表达式初始化的 IntPredicate：

```
IntPredicate even = value -> value % 2 == 0;
IntPredicate greaterThan5 = value -> value > 5;
```

要查找 IntStream 中所有大于 5 的偶数整数，可以将以下组合的 IntPredicate 传递给 IntStream 方法 filter：

```
even.and(greaterThan5)
```

与 IntPredicate 类似，函数式接口 Predicate 表示一个方法，该方法返回一个布尔值，指示其参数是否满足条件。Predicate 还包含 and 和 or 方法用于组合谓词，以及 negate 方法用于反转谓词的布尔值。

## 17.12.4 将员工映射为唯一姓氏字符串

您之前使用 map 操作对 int 值进行计算，将 int 转换为 String，并将 String 转换为大写字母。图 17.18 将一种类型的对象（Employee）映射为另一种类型的对象（String）。第 75–79 行中的流管道执行以下任务：

- 第 75 行创建一个 `Stream<Employee>`。
- 第 76 行使用未绑定的实例方法引用 `Employee::getName` 作为方法 `map` 的函数参数，将 `Employee` 映射为其姓氏。结果是一个仅包含 `Employee` 姓氏的 `Stream<String>`。
- 第 77 行在 `Stream<String>` 上调用 `Stream` 方法 `distinct` 以消除任何重复的 `String`——得到的流仅包含唯一姓氏。
- 第 78 行对唯一姓氏进行排序。
- 最后，第 79 行执行终端 `forEach` 操作，该操作处理流管道并按排序顺序输出唯一姓氏。

第 84–87 行按姓氏然后名字对 `Employee` 进行排序，然后使用 `Employee` 实例方法 `getName`（第 86 行）将 `Employee` 映射为 `String`，并在终端 `forEach` 操作中显示排序后的名称。

```
// display unique employee last names sorted
System.out.printf("%nUnique employee last names:%n");
list.stream()
     .map(Employee::getLastName)
     .distinct()
     .sorted()
     .forEach(System.out::println);

// display only first and last names
System.out.printf("%nEmployee names in order by last name then first name:%n");
list.stream()
     .sorted(thenComparing(Employee::getLastName)
              .thenComparing(Employee::getFirstName))
     .map(Employee::getName)
     .forEach(System.out::println);
```

![](img/4280821619cd5e3c795c4b5e26f298e0_782_0.png)

```
Employee names in order by last name then first name:
Jason Blue
Wendy Brown
Ashley Green
James Indigo
Luke Indigo
Matthew Indigo
Jason Red
```

图 17.18 | 将 Employee 对象映射为姓氏和全名。（第 2 部分，共 2 部分。）

## 17.12.5 按部门对员工进行分组

此前，我们使用终端流操作 collect 将流元素连接为字符串表示，并将流元素放入 List 集合中。图 17.19 使用 Stream 方法 collect（第 93 行）按部门对员工进行分组。

```
// group Employees by department
System.out.printf("%nEmployees by department:%n");
Map<String, List<Employee>> groupedByDepartment =
list.stream()
.collect(Collectors.groupingBy(Employee::getDepartment));
groupedByDepartment.forEach(
(department, employeesInDepartment) -> {
System.out.printf("%n%n%s", department);
employeesInDepartment.forEach(
employee -> System.out.printf(" %s%n", employee));
}
);
```

```
Employees by department:
Sales
Matthew Indigo 3587.50 Sales
Jason Blue 3200.00 Sales
IT
Jason Red 5000.00 IT
Ashley Green 7600.00 IT
Luke Indigo 6200.00 IT
Marketing
James Indigo 4700.77 Marketing
Wendy Brown 4236.40 Marketing
```

图 17.19 | 按部门对员工进行分组。

请回顾，collect 的参数是一个 Collector，它指定如何将数据汇总为有用的形式。在此示例中，我们使用 Collectors 静态方法 groupingBy 返回的 Collector，该方法接收一个对流中的对象进行分类的 Function。

此 Function 返回的值用作 Map 集合中的键。默认情况下，相应的值是包含给定类别中流元素的 List。当将此 Collector 与方法 collect 一起使用时，结果是一个 Map<String, List<Employee>>，其中每个 String 键是一个部门，每个 List<Employee> 包含该部门中的员工。我们将此 Map 分配给变量 groupedByDepartment，我们在第 94–100 行中使用它来显示按部门分组的员工。Map 方法 forEach 对 Map 的每个键值对执行操作——在此示例中，键是部门，值是给定部门中的员工集合。传递给此方法的参数是实现函数式接口 BiConsumer 的对象，该接口表示一个不返回结果的两参数方法。对于 Map，第一个参数表示键，第二个参数表示相应的值。

## 17.12.6 统计每个部门的员工数量

图 17.20 再次演示了 Stream 方法 collect 和 Collectors 静态方法 groupingBy，但在此示例中，我们统计每个部门中的员工数量。此处所示技术使我们能够将分组和归约合并为单一操作。

```
// count number of Employees in each department
System.out.printf("%nCount of Employees by department:%n");
Map<String, Long> employeeCountByDepartment =
   list.stream()
      .collect(Collectors.groupingBy(Employee::getDepartment,
         Collectors.counting()));
employeeCountByDepartment.forEach(
   (department, count) -> System.out.printf(
      "%s has %d employee(s)%n", department, count));
```

```
Count of Employees by department:
Sales has 2 employee(s)
IT has 3 employee(s)
Marketing has 2 employee(s)
```

图 17.20 | 统计每个部门中的员工数量。

第 104–107 行中的流管道生成一个 Map<String, Long>，其中每个 String 键是部门名称，相应的 Long 值是该部门中的员工数量。在此示例中，我们使用接收两个参数的 Collectors 静态方法 groupingBy 的一个版本：

- 第一个是对流中的对象进行分类的 Function，以及
- 第二个是另一个 Collector（称为下游 Collector），用于收集由 Function 分类的对象。

我们将 Collectors 静态方法 counting 的调用作为第二个参数。生成的 Collector 将给定分类中的元素归约为这些元素的计数。

