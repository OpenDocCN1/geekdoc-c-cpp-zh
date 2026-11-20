

```java
public class SetTest {
   public static void main(String[] args) {
      // create and display a List<String>
      String[] colors = {"red", "white", "blue", "green", "gray",
         "orange", "tan", "white", "cyan", "peach", "gray", "orange"};
      List<String> list = Arrays.asList(colors);
      System.out.printf("List: %s%n", list);

      // eliminate duplicates then print the unique values
      printNonDuplicates(list);
   }

   // create a Set from a Collection to eliminate duplicates
   private static void printNonDuplicates(Collection<String> values) {
      // create a HashSet
      Set<String> set = new HashSet<>(values);

      System.out.printf("%nNonduplicates are: ");

      for (String value : set) {
         System.out.printf("%s ", value);
      }

      System.out.println();
   }
}
```

```
List: [red, white, blue, green, gray, orange, tan, white, cyan, peach, gray, orange]
Nonduplicates are: tan green peach cyan red orange gray white blue
```

图 16.15 | 使用 HashSet 从字符串数组中删除重复值。（第 2 部分，共 2 部分）。

## 排序集

排序集 集合框架还包括 SortedSet 接口（它扩展 Set），用于按排序顺序维护其元素的集合——要么是元素的自然顺序（例如，数字按升序排列），要么是由 Comparator 指定的顺序。类 TreeSet 实现 SortedSet。图 16.16 中的程序将字符串放入 TreeSet 中。字符串在添加到 TreeSet 时会被排序。此示例还演示了范围视图方法，这些方法使程序能够查看集合的一部分。

```java
// Fig. 16.16: SortedSetTest.java
// Using SortedSets and TreeSets.
import java.util.Arrays;
import java.util.SortedSet;
import java.util.TreeSet;
```

图 16.16 | 使用 SortedSets 和 TreeSets。（第 1 部分，共 2 部分）。

```java
public class SortedSetTest {
   public static void main(String[] args) {
      // create TreeSet from array colors
      String[] colors = { "yellow", "green", "black", "tan", "grey",
         "white", "orange", "red", "green" };
      SortedSet<String> tree = new TreeSet<>(Arrays.asList(colors));

      System.out.print("sorted set: ");
      printSet(tree);

      // get headSet based on "orange"
      System.out.print("headSet (\"orange\"): ");
      printSet(tree.headSet("orange"));

      // get tailSet based upon "orange"
      System.out.print("tailSet (\"orange\"): ");
      printSet(tree.tailSet("orange"));

      // get first and last elements
      System.out.printf("first: %s\n", tree.first());
      System.out.printf("last : %s\n", tree.last());
   }

   // output SortedSet using enhanced for statement
   private static void printSet(SortedSet<String> set) {
      for (String s : set) {
         System.out.printf("%s ", s);
      }
      System.out.println();
   }
}
```

> 排序集：black green grey orange red tan white yellow
> headSet ("orange"): black green grey
> tailSet ("orange"): orange red tan white yellow
> first：black
> last：yellow

图 16.16 | 使用 SortedSets 和 TreeSets。（第 2 部分，共 2 部分）。

第 12 行创建一个包含数组 colors 元素的 TreeSet<String>，然后将新的 TreeSet<String> 赋给 SortedSet<String> 变量 tree。第 15 行使用方法 printSet（第 31–37 行，我们稍后讨论）输出初始字符串集合。第 19 行调用 TreeSet 方法 headSet 以获取 TreeSet 的子集，其中每个元素都小于 “orange”。然后使用 printSet 输出 headSet 返回的视图。如果对子集进行任何更改，原始 TreeSet 也会随之更改，因为 headSet 返回的子集是 TreeSet 的一个视图。

第 23 行调用 TreeSet 方法 tailSet 以获取每个元素大于或等于 “orange” 的子集，然后输出结果。通过 tailSet 视图所做的任何更改都会应用到原始 TreeSet。第 26–27 行分别调用 SortedSet 方法 first 和 last 以获取集合中的最小元素和最大元素。

方法 printSet（第 31–37 行）接受一个 SortedSet 作为参数并将其打印。第 32–34 行使用增强 for 语句打印 SortedSet 的每个元素。

## 16.10 映射

映射将键关联到值。Map 中的键必须是唯一的，但关联的值不必是唯一的。如果 Map 同时包含唯一键和唯一值，则称其实现一对一映射。如果只有键是唯一的，则称其实现多对一映射——多个键可以映射到同一个值。

映射与集合不同之处在于，映射包含键和值，而集合仅包含值。实现 Map 接口的两个类是 HashMap 和 TreeMap。HashMap 在哈希表中存储元素，TreeMap 在树中存储元素。本节讨论哈希表，并提供一个使用 HashMap 存储键值对的示例。接口 SortedMap 扩展 Map 并按排序顺序维护其键——要么是元素的自然顺序，要么是由 Comparator 指定的顺序。类 TreeMap 实现 SortedMap。

### 基于哈希表的映射实现

当程序创建对象时，可能需要高效地存储和检索它们。如果数据的某些方面直接与数值键匹配，且键是唯一且紧凑的，则使用数组存储和检索信息是高效的。如果你有 100 名员工，他们的社会安全号码为九位数，并且你想使用社会安全号码作为键来存储和检索员工数据，则该任务将需要一个包含超过 8 亿个元素的数组，因为根据社会安全管理局网站，九位数社会安全号码必须以 001–899 开头（不包括 666）。

![](img/4280821619cd5e3c795c4b5e26f298e0_731_0.png)

这对于几乎所有使用社会安全号码作为键的应用程序来说都不切实际。拥有如此大型数组的程序可以通过简单地使用社会安全号码作为数组索引，来实现存储和检索员工记录的高性能。

许多应用程序都有这个问题——即，键的类型不正确（例如，不是对应数组下标的正整数），或者类型正确，但 _危险地_ 分布在 _巨大范围_ 上。需要一种高速方案，将社会安全号码、库存零件号等键转换为唯一的数组索引。然后，当应用程序需要存储某项内容时，该方案可以快速将应用程序键转换为索引，并将记录存储在数组的该槽位中。检索也是同样的方式：一旦应用程序拥有要检索其数据记录的键，应用程序只需对键应用转换——这将生成存储和检索数据的数组索引。

我们在这里描述的方案称为哈希的技术的基础。为什么叫这个名字？当我们将键转换为数组索引时，我们实际上是打乱比特位，形成一种“混杂”或“哈希”数字。该数字除了在存储和检索特定数据记录方面的用途之外，实际上没有真正的意义。

该方案中的一个故障称为冲突——当两个不同的键“哈希到”数组中的同一单元格（或元素）时就会发生这种情况。我们不能在同一空间存储两个值，因此需要为所有哈希到特定数组索引的值（第一个值以外）找到替代位置。有许多方案可以做到这一点。一种是“再次哈希”（即，对键应用另一种哈希转换，以提供数组中的下一个候选单元格）。哈希过程旨在 *分散* 表中的值，因此假设只需几次哈希就能找到可用单元格。

另一种方案使用一次哈希来定位第一个候选单元格。如果该单元格已被占用，则按顺序搜索后续单元格，直到找到可用单元格。检索也是同样的方式：对键进行一次哈希以确定初始位置并检查是否包含所需数据。如果包含，则搜索结束。如果不包含，则按线性顺序搜索后续单元格，直到找到所需数据。

解决哈希表冲突最流行的方案是让表中的每个单元格成为一个哈希“桶”，通常是哈希到该单元格的所有键值对的链表。这是 Java 的 HashMap 类（来自 java.util 包）所采用的方案。HashMap 实现 Map 接口。

哈希表的负载因子会影响哈希方案的性能。负载因子是哈希表中已占用单元格数与哈希表中单元格总数的比率。该比率越接近 1.0，冲突的可能性就越大。

**性能提示 16.1**

哈希表中的负载因子是内存空间/执行时间权衡的经典示例：通过增加负载因子，我们可以获得更好的内存利用率，但由于哈希冲突增加，程序运行速度会变慢。通过降低负载因子，我们可以获得更好的程序速度。由于哈希冲突减少，内存利用率会变差，因为哈希表的更大一部分保持为空。

计算机科学学生在称为“数据结构”和“算法”的课程中学习哈希方案。HashMap 类使你可以使用哈希而无需实现哈希表机制——这是重用的经典示例。这一概念在我们研究面向对象编程时至关重要。如前几章所述，类封装并隐藏复杂性（即实现细节），并提供用户友好的接口。正确地构建类以表现出这种行为是面向对象编程领域最受重视的技能之一。图 16.17 使用 HashMap 来统计字符串中每个单词出现的次数。

第 12 行创建一个带有默认初始容量（16 个元素）和默认负载因子（0.75）的空 HashMap——这些默认值内置于 HashMap 的实现中。当 HashMap 中已占用槽位的数量大于容量乘以负载因子时，容量会自动翻倍。HashMap 是一个泛型类，接受两个类型参数——键的类型（即 String）和值的类型（即 Integer）。请记住，传递给泛型类的类型参数必须是引用类型，因此第二个类型参数是 Integer，而不是 int。

```java
1 // Fig. 16.17: WordTypeCount.java
2 // Program counts the number of occurrences of each word in a String.
3
4 import java.util.Map;
5 import java.util.HashMap;
6 import java.util.TreeSet;
7 import java.util.Scanner;
```

