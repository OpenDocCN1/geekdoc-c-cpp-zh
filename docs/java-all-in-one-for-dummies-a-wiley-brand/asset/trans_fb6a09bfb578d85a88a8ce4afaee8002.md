

假设你只想列出法术，而不包括魅咒或诅咒。使用传统的 for-each 循环，你可以这样做：

```
for (Spell spell : spells)
{
   if (spell.type == Spell.SpellType.SPELL)
      System.out.println(spell.name);
}
```

在这里，if 语句仅选择法术，因此不会列出魅咒和诅咒。

下面是使用流实现的相同功能：

```
spells.stream()
   .filter(s -> s.type == Spell.SpellType.SPELL)
   .forEach(s -> System.out.println(s));
```

在此示例中，stream 方法将 ArrayList 转换为流。然后使用流的 filter 方法仅选择 SPELL 项。最后，forEach 方法将所选项发送到控制台。请注意，Lambda 表达式在 forEach 方法和 filter 方法中都有使用。

Stream 类的 filter 方法返回一个 Stream 对象。因此，可以对第一个 filter 的结果应用第二个 filter，如下所示：

```
spells.parallelStream()
   .filter(s -> s.type == Spell.SpellType.SPELL)
   .filter(s -> s.name.toLowerCase().startsWith("a"))
   .forEach(s -> System.out.println(s));
```

在此示例中，仅列出以字母 A 开头的法术。

![](img/a7a3ea72276c112c1453bb006c12f3e8_461_0.png)

术语 pipeline 常用于描述一系列方法调用，这些调用首先创建一个流，然后通过调用 filter 等方法以各种方式操作该流，最后通过调用不返回另一个流对象的方法（例如 forEach）来结束。

## 深入了解 Stream 接口

Stream 接口定义了约 40 个方法。此外，三个相关接口——DoubleStream、IntStream 和 LongStream——扩展了 Stream 接口，以定义特定于单个数据类型（double、int 和 long）的操作。表 6-1 列出了这些接口中最常用的方法。

## 表 6-1 Stream 接口及相关接口

| 返回流的方法 | 说明 |
|---|---|
| `Stream distinct()` | 返回由输入流中不同的元素组成的流。换句话说，重复项已被删除。 |
| `Stream limit(long maxSize)` | 返回包含不超过 maxSize 个元素的流，这些元素源自输入流。 |
| `Stream filter(Predicate<? super T> predicate)` | 返回由输入流中与谓词条件匹配的元素组成的流。 |
| `Stream sorted()` | 使用流的数据类型的自然排序方法，以排序顺序返回流元素。 |
| `Stream sorted(Comparator<? super T> comparator)` | 使用指定的 Comparator 函数以排序顺序返回流元素。Comparator 函数接受两个参数，如果第一个小于第二个则返回负值，如果相等则返回零，如果第一个大于第二个则返回正值。 |
| **映射方法** | **说明** |
| `<R> Stream<R> map(Function<? super T,? extends R> mapper)` | 通过将 mapper 函数应用于输入流的每个元素来创建并返回一个流。 |
| `DoubleStream mapToDouble(ToDoubleFunction<? super T> mapper)` | 通过将 mapper 函数应用于输入流的每个元素来创建并返回一个 DoubleStream。 |
| `IntStream mapToInt(ToIntFunction<? super T> mapper)` | 通过将 mapper 函数应用于输入流的每个元素来创建并返回一个 IntStream。 |
| `LongStream mapToLong(ToLongFunction<? super T> mapper)` | 通过将 mapper 函数应用于输入流的每个元素来创建并返回一个 LongStream。 |
| **终端和聚合方法** | **说明** |
| `void forEach(Consumer<? super T> action)` | 对输入流的每个元素执行该操作。 |

## 表 6-1（续）

| 终端和聚合方法 | 说明 |
| :--- | :--- |
| `void forEachOrdered(Consumer<? super T> action)` | 对输入流的每个元素执行该操作，并确保输入流的元素按顺序处理。 |
| `long count()` | 返回流中的元素数量。 |
| `Optional<T> max(Comparator<? super T> comparator)` | 返回流中最大的元素。 |
| `Optional<T> min(Comparator<? super T> comparator)` | 返回流中最小的元素。 |
| `OptionalDouble average()` | 返回流中元素的平均值。仅适用于 DoubleStream、IntStream 和 LongStream。 |
| `resultType sum()` | 返回流中元素的总和。结果类型为 DoubleStream 的 double、IntStream 的 int 和 LongStream 的 long。 |
| `resultType summaryStatistics()` | 返回一个汇总统计对象，该对象包含名为 getCount、getSum、getAverage、getMax 和 getMin 的属性方法，用于获取流中元素的相关统计信息。结果类型为 IntStream 的 IntSummaryStatistics、DoubleStream 的 DoubleSummaryStatistics 和 LongStream 的 LongSummaryStatistics。 |

表 6-1 中的第一组方法定义了返回其他 Stream 对象的方法。这些方法中的每一种都以某种方式操作流，然后将修改后的流传递到管道下游，由另一个操作进行处理。

filter 方法是最常用的流方法之一。它的参数（称为谓词）是一个返回布尔值的函数。该函数针对流中的每个元素调用一次，并传递一个包含待检查元素的单个参数。如果该方法返回 true，则元素会传递给结果流；如果返回 false，则元素不会被传递。

实现 filter 谓词的最简单方法是使用指定条件表达式的 Lambda 表达式。例如，以下 Lambda 表达式检查流元素的 name 字段，如果它以字母 a（不区分大小写）开头，则返回 true：

```
s -> s.name.toLowerCase().startsWith("a")
```

第一组中的其他方法允许你限制流中的元素数量或对流元素进行排序。要对流进行排序，可以使用元素的自然排序顺序，也可以提供自己的比较器函数。

表 6-1 中的第二组方法称为映射方法，因为它们将元素类型为一种类型的流转换为元素类型为另一种类型的流。你必须作为参数传递的映射函数负责将数据从第一种类型转换为第二种类型。

映射方法的一个常见用途是将复杂类型的流转换为 double、int 或 long 类型的简单数值流，然后可以使用这些值执行求和或平均等聚合计算。例如，假设 HP 的法术正在出售，且 Spell 类包含一个名为 price 的公共字段。要计算所有法术的平均价格，你首先需要将 Spell 对象的流转换为 double 流。为此，你使用 mapToDouble 方法。映射函数只需返回 price 字段：

```
.mapToDouble(s -> s.price)
```

表 6-1 中最后一组的方法称为终端方法，因为它们不返回另一个流。因此，它们始终是流管道中调用的最后一个方法。

你已经看到 forEach 方法的实际应用；它提供一个针对流中每个元素调用一次的函数。请注意，在迄今所示的示例中，要在每个元素上执行的函数仅包含单个方法调用，因此我已将其直接包含在 Lambda 表达式中。如果函数更复杂，你可以将其隔离在自己的方法中。然后，Lambda 表达式应调用定义该函数的方法。

聚合方法对流中的所有元素执行计算，然后返回结果。在聚合方法中，count 非常简单直接。它只需返回流中的元素数量。其他聚合方法需要稍作解释，因为它们返回可选数据类型。可选数据类型是一个可能包含值，也可能不包含值的对象。

