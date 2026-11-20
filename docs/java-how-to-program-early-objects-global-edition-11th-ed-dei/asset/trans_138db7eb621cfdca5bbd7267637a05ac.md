

| Interface | Description |
|---|---|
| Function<T,R> | 表示一个单参数方法，它对参数执行任务并返回结果——结果的类型可能与参数不同。你传递给 IntStream 方法 mapToObj（第 17.6 节）的 lambda 实现了接口 IntFunction——这是 Function 的 int 特化版本。后续章节将展示更多 Function 的示例。 |
| Predicate<T> | 表示一个单参数方法，它返回布尔结果。确定参数是否满足条件。你传递给 IntStream 方法 filter（第 17.4 节）的 lambda 实现了接口 IntPredicate——这是 Predicate 的 int 特化版本。后续章节将展示更多 Predicate 的示例。 |
| Supplier<T> | 表示一个无参数方法，它返回结果。常用于创建一个集合对象，用于存放流操作的结果。从第 17.13 节开始，你将看到多个 Supplier 的示例。 |
| UnaryOperator<T> | 表示一个单参数方法，它返回与参数相同类型的结果。你在第 17.3 节中传递给 IntStream 方法 map 的 lambda 实现了 IntUnaryOperator——这是 UnaryOperator 的 int 特化版本。后续章节将展示更多 UnaryOperator 的示例。 |

图 17.10 | java.util.function 包中的六个基本泛型函数式接口。

## 17.9 Lambda 表达式：深入探讨

### 类型推断与 Lambda 的目标类型

Lambda 表达式可以在任何期望函数式接口的地方使用。Java 编译器通常可以从 Lambda 使用的上下文中 _推断_ Lambda 参数的类型以及 Lambda 返回的类型。这由 Lambda 的目标类型决定——即代码中 Lambda 出现位置所期望的函数式接口类型。例如，在图 17.4 的流管道中对 IntStream 方法 map 的调用中

```java
IntStream.rangeClosed(1, 10)
        .map((int x) -> {return x * 2;})
        .sum()
```

目标类型是 IntUnaryOperator，它表示一个接受一个 int 参数并返回 int 结果的方法。在这种情况下，Lambda 参数的类型被显式声明为 int，编译器 _推断_ Lambda 的返回类型为 int，因为这是 IntUnaryOperator 所要求的。

编译器还可以 _推断_ Lambda 参数的类型。例如，在图 17.7 的流管道中对 IntStream 方法 filter 的调用中

```java
IntStream.rangeClosed(1, 10)
        .filter(x -> x % 2 == 0)
        .map(x -> x * 3)
        .sum()
```

目标类型是 Predicate，它表示一个接受一个 int 参数并返回布尔结果的方法。在这种情况下，编译器 _推断_ Lambda 参数 x 的类型为 int，因为这是 IntPredicate 所要求的。在我们的示例中，我们通常让编译器推断 Lambda 参数的类型。

### 作用域与 Lambda

与方法不同，Lambda 没有自己的作用域。例如，你不能使用与同名局部变量相同的 Lambda 参数来遮蔽封闭方法的局部变量。在这种情况下会发生编译错误，因为方法的局部变量和 Lambda 参数位于同一作用域中。

### 捕获 Lambda 与 final 局部变量

引用封闭方法中变量（即 Lambda 的词法作用域）的 Lambda 是捕获 Lambda。对于这样的 Lambda，编译器会捕获局部变量的值并将其与 Lambda 一起存储，以确保 Lambda 在最终执行时可以使用该值。这很重要，因为你可以将 Lambda 传递给另一个方法，该方法在 Lambda 的词法作用域不再存在后执行该 Lambda。

Lambda 在其词法作用域中引用的任何局部变量都必须是 final。这样的变量可以显式声明为 final，也可以是 effectively final（Java SE 8）。对于一个 effectively final 变量，编译器推断该局部变量本可以声明为 final，因为其封闭方法在变量声明和初始化后从未修改该变量。

## 17.10 Stream<Integer> 操作

[本节需要第 10.9–10.10 节介绍的接口概念。]

到目前为止，我们已处理 IntStream。Stream 对引用类型对象执行任务。IntStream 只是一个针对 int 优化的 Stream，它提供常用 int 操作的方法。图 17.11 对 Stream<Integer> 执行过滤和排序，使用与先前示例类似的技术，并展示如何将流管道的结果放入新集合中以供后续处理。在后续示例中，我们将处理其他引用类型的 Stream。

```java
// Fig. 17.11: ArraysAndStreams.java
// Demonstrating lambdas and streams with an array of Integers.
import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

public class ArraysAndStreams {
   public static void main(String[] args) {
      Integer[] values = {2, 9, 5, 0, 3, 7, 1, 4, 8, 6};

      // display original values
      System.out.printf("Original values: %s%n", Arrays.asList(values));

// sort values in ascending order with streams
System.out.printf("Sorted values: %s%n",
Arrays.stream(values)
.sorted()
.collect(Collectors.toList()));

// values greater than 4
List<Integer> greaterThan4 =
Arrays.stream(values)
.filter(value -> value > 4)
.collect(Collectors.toList());
System.out.printf("Values greater than 4: %s%n", greaterThan4);

// filter values greater than 4 then sort the results
System.out.printf("Sorted values greater than 4: %s%n",
Arrays.stream(values)
.filter(value -> value > 4)
.sorted()
.collect(Collectors.toList()));

// greaterThan4 List sorted with streams
System.out.printf(
"Values greater than 4 (ascending with streams): %s%n",
greaterThan4.stream()
.sorted()
.collect(Collectors.toList()));
   }
}
```

原始值：[2, 9, 5, 0, 3, 7, 1, 4, 8, 6]
排序后的值：[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
大于 4 的值：[9, 5, 7, 8, 6]
大于 4 的排序后的值：[5, 6, 7, 8, 9]
大于 4 的值（使用流升序）：[5, 6, 7, 8, 9]

图 17.11 | 使用整数数组演示 Lambda 和流。（第 2 部分，共 2 部分）

在整个示例中，我们使用用 int 值初始化的 Integer 数组 values（第 9 行）——编译器将每个 int 装箱为 Integer 对象。第 12 行在执行任何流处理之前显示 values 的内容。Arrays 类的 asList 方法为 values 数组创建一个 List<Integer> 视图。泛型接口 List（在第 16 章中详细讨论）由 ArrayList（第 7 章）等集合实现。第 12 行显示 List<Integer> 的默认 String 表示形式，它由方括号（[ 和 ]）包含的逗号分隔元素列表组成——我们在整个示例中使用此 String 表示形式。我们将在第 17.10.1–17.10.5 节中逐步讲解其余代码。

### 17.10.1 创建 Stream<Integer>

类 Arrays 的 stream 方法可用于从对象数组创建 Stream——例如，第 16 行生成一个 Stream<Integer>，因为 stream 的参数是一个 Integer 数组。接口 Stream（java.util.stream 包）是用于对任何 *引用* 类型执行流操作的泛型接口。被处理的对象类型由 Stream 的源确定。

类 Arrays 还提供了 stream 方法的重载版本，用于从 int、long 和 double 数组或数组中的元素范围创建 IntStream、LongStream 和 DoubleStream。

### 17.10.2 对流进行排序并收集结果

第 16–18 行的流管道

```java
Arrays.stream(values)
.sorted()
.collect(Collectors.toList())
```

使用流技术对 values 数组进行排序并将结果收集到 List<Integer> 中。首先，第 16 行从 values 创建一个 Stream<Integer>。接下来，第 17 行调用 Stream 方法 sorted 对元素进行排序——这会生成一个中间 Stream<Integer>，其中值按升序排列。（第 17.11.3 节讨论如何按降序排列。）

### 创建包含流管道结果的新集合

处理流时，你通常会创建包含结果的新集合，以便以后可以对其执行操作。为此，你可以使用 Stream 的终端操作 collect（图 17.11，第 18 行）。在处理流管道时，方法 collect 执行可变缩减操作，它创建一个 List、Map 或 Set 并通过将流管道的结果放入集合来修改它。你也可以使用可变缩减操作 toArray 将结果放入 Stream 元素类型的新数组中。

第 18 行的 collect 方法版本将其实现接口 Collector（java.util.stream 包）的对象作为参数，该接口指定如何执行可变缩减。类 Collectors（java.util.stream 包）提供返回预定义 Collector 实现的静态方法。Collectors 方法 toList（第 18 行）返回一个 Collector，它将 Stream<Integer> 的元素放入 List<Integer> 集合中。在第 15–18 行，生成的 List<Integer> 通过隐式调用其 toString 方法来显示。

可变缩减可选择性地执行最终数据转换。例如，在图 17.8 中，我们使用 Collectors 方法 joining 返回的对象调用了 IntStream 方法 collect。在幕后，此 Collector 使用 StringJoiner（java.util 包）连接流元素的 String 表示形式，然后调用 StringJoiner 的 toString 方法将结果转换为 String。我们将在第 17.12 节中展示其他 Collector。有关更多预定义 Collector，请访问：

https://docs.oracle.com/javase/8/docs/api/java/util/stream/Collectors.html

### **17.10.3 过滤流并存储结果以供后续使用**

图 17.11 中第 21–24 行的流管道

```java
List<Integer> greaterThan4 =
Arrays.stream(values)
.filter(value -> value > 4)
.collect(Collectors.toList());
```

