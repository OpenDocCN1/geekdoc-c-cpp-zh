

```
// Fig. 20.17: SortedSetTest.java
// Using SortedSets and TreeSets.
import java.util.Arrays;
import java.util.SortedSet;
import java.util.TreeSet;

public class SortedSetTest
{
   public static void main( String[] args )
   {
      // create TreeSet from array colors
      String[] colors = { "yellow", "green", "black", "tan", "grey",
         "white", "orange", "red", "green" };
      SortedSet< String > tree =
         new TreeSet< String >( Arrays.asList( colors ) );

      System.out.print( "sorted set: " );
      printSet( tree ); // output contents of tree

      // get headSet based on "orange"
      System.out.print( "headSet (\"orange\"): " );
      printSet( tree.headSet( "orange" ) );

      // get tailSet based on "orange"
      System.out.print( "tailSet (\"orange\"): " );
      printSet( tree.tailSet( "orange" ) );

      // get first and last elements
      System.out.printf( "first: %s\n", tree.first() );
      System.out.printf( "last : %s\n", tree.last() );
   } // end main

   // output SortedSet using enhanced for statement
   private static void printSet( SortedSet< String > set )
   {
      for ( String s : set )
         System.out.printf( "%s ", s );
      System.out.print( "\n" );
   } // end method printSet
} // end class SortedSetTest
```

```
sorted set: black grey orange red tan white yellow
headSet ("orange"): black grey
tailSet ("orange"): orange red tan white yellow
first: black
last : yellow
```

## Fig. 20.17 | 使用 SortedSets 和 TreeSets。

使用方法 printSet（第 34–40 行）输出初始字符串集合，我们稍后将讨论该方法。第 22 行调用 TreeSet 方法 headSet 以获取 TreeSet 的一个子集，其中每个元素都小于 "orange"。然后使用 printSet 输出 headSet 返回的视图。如果对子集进行任何更改，也会对原始 TreeSet 进行相应更改，因为 headSet 返回的子集是 TreeSet 的一个视图。

第 26 行调用 TreeSet 方法 tailSet 以获取每个元素大于或等于 “orange” 的子集，然后输出结果。通过 tailSet 视图所做的任何更改都会应用到原始 TreeSet。第 29–30 行分别调用 SortedSet 方法 first 和 last 以获取集合中的最小元素和最大元素。

方法 printSet（第 34–40 行）接受一个 SortedSet 作为参数并将其打印。第 36–37 行使用增强 for 语句打印 SortedSet 中的每个元素。

## 20.11 映射

映射将键关联到值。Map 中的键必须是唯一的，但关联的值不必唯一。如果 Map 同时包含唯一键和唯一值，则称其实现一对一映射。如果只有键是唯一的，则称其实现多对一映射——多个键可以映射到同一个值。

映射与集合不同之处在于，映射包含键和值，而集合仅包含值。实现 Map 接口的多个类中有三个是 Hashtable、HashMap 和 TreeMap。Hashtable 和 HashMap 在哈希表中存储元素，而 TreeMap 在树中存储元素。本节讨论哈希表，并提供一个使用 HashMap 存储键/值对的示例。接口 SortedMap 扩展 Map 并按排序顺序维护其键——要么是元素的自然顺序，要么是由 Comparator 指定的顺序。类 TreeMap 实现 SortedMap。

### 基于哈希表的映射实现

当程序创建新类型或现有类型的对象时，可能需要高效地存储和检索它们。如果数据的某些方面直接匹配数值键值，且键是唯一且紧凑的，那么使用数组存储和检索信息是高效的。如果你有 100 名员工，他们的社会安全号码为九位数，并且想要使用社会安全号码作为键来存储和检索员工数据，那么该任务将需要一个包含超过 7 亿个元素的数组，因为根据社会安全管理局网站 www.socialsecurity.gov/employer/stateweb.htm，九位数社会安全号码必须以 001–773 开头。

对于几乎所有使用社会安全号码作为键的应用程序来说，这都不切实际。拥有如此大型数组的程序可以通过简单地使用社会安全号码作为数组索引，来实现存储和检索员工记录的高性能。

许多应用程序都存在这个问题——即键的类型不正确（例如，不是对应数组下标的正整数），或者类型正确，但在巨大的范围内稀疏分布。需要一种高速方案，将社会安全号码、库存零件号等键转换为唯一的数组索引。然后，当应用程序需要存储某项内容时，该方案可以快速将应用程序的键转换为索引，并将记录存储在数组的相应位置。检索的方式相同：一旦应用程序拥有要检索其数据记录的键，它只需对该键应用转换——这将生成存储和检索数据的数组索引。

我们在这里描述的方案是称为哈希的技术的基础。为什么叫这个名字？当我们将键转换为数组索引时，我们实际上是将比特打乱，形成一种“混杂”或“哈希”的数字。该数字除了在存储和检索特定数据记录方面有用之外，实际上没有实际意义。

该方案中的一个故障称为冲突——当两个不同的键“哈希到”数组中的同一个单元格（或元素）时就会发生冲突。我们不能在同一空间存储两个值，因此需要为所有哈希到特定数组索引的值（除了第一个值之外）找到一个替代位置。有许多方法可以做到这一点。一种是“再次哈希”（即，对键应用另一种哈希转换，以在数组中提供下一个候选单元格）。哈希过程旨在将值分布在整个表中，因此假设只需几次哈希就能找到一个可用单元格。

另一种方案使用一次哈希来定位第一个候选单元格。如果该单元格已被占用，则按顺序搜索后续单元格，直到找到可用单元格。检索的工作方式相同：对键进行一次哈希以确定初始位置并检查是否包含所需数据。如果包含，搜索结束。如果不包含，则按线性顺序搜索后续单元格，直到找到所需数据。

解决哈希表冲突最流行的方案是让表中的每个单元格成为一个哈希“桶”，通常是哈希到该单元格的所有键/值对的链表。这是 Java 的 HashTable 和 HashMap 类（来自包 java.util）实现的方案。Hashtable 和 HashMap 都实现 Map 接口。它们之间的主要区别在于，HashMap 是不同步的（多个线程不应同时修改 HashMap）并且允许 null 键和 null 值。

哈希表的负载因子会影响哈希方案的性能。负载因子是哈希表中已占用单元格数与哈希表中单元格总数的比率。该比率越接近 1.0，冲突的可能性就越大。

> **性能提示 20.2**
> 
> 哈希表中的负载因子是内存空间/执行时间权衡的经典示例：通过增加负载因子，我们可以获得更好的内存利用率，但由于哈希冲突增加，程序运行速度会变慢。通过降低负载因子，由于哈希冲突减少，我们可以获得更好的程序速度，但内存利用率会变差，因为哈希表的较大部分保持为空。

哈希表难以编程。计算机科学学生在称为“数据结构”和“算法”的课程中学习哈希方案。Hashtable 和 HashMap 类使你能够使用哈希，而无需实现哈希表机制。这一概念在我们研究面向对象编程时至关重要。如前几章所述，类封装并隐藏复杂性（即实现细节），并提供用户友好的接口。恰当地设计类以表现出这种行为是面向对象编程领域最受重视的技能之一。图 20.18 使用 HashMap 来统计字符串中每个单词出现的次数。

```
// Fig. 20.18: WordTypeCount.java
// Program counts the number of occurrences of each word in a String.
import java.util.Map;
import java.util.HashMap;
import java.util.Set;
import java.util.TreeSet;
```

