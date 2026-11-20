

大 O 关注算法的运行时间随处理项目数量的增长方式。假设一个算法需要 $n^2$ 次比较。处理四个元素时，算法需要 16 次比较；处理八个元素时，需要 64 次比较。使用此算法时，_翻倍_ 元素数量会_使_比较次数_变为四倍_。考虑一个类似的算法，需要 $n^2/2$ 次比较。处理四个元素时，算法需要 8 次比较；处理八个元素时，需要 32 次比较。同样，_翻倍_ 元素数量会_使_比较次数_变为四倍_。这两种算法都随 $n$ 的平方增长，因此大 O 忽略常数，两种算法都被认为是 $O(n^2)$，这被称为平方运行时间，读作“$n$ 平方的量级”或更简单地称为“$n$ 平方量级”。

当 $n$ 较小时，$O(n^2)$ 算法（在当今的计算机上）不会显著影响性能，但随着 $n$ 增长，你会开始注意到性能下降。在百万级元素数组上运行的 $O(n^2)$ 算法将需要一万亿次“操作”（每次操作可能执行多条机器指令）。我们在当前的台式计算机上测试了本章中一个 $O(n^2)$ 算法，它运行了七分钟。十亿级元素数组（在当今的大数据应用中并不罕见）将需要一千万亿次操作，在同一台台式计算机上大约需要 13.3 年才能完成！不幸的是，$O(n^2)$ 算法很容易编写，如你在本章中将看到的。你还将看到具有更有利大 O 指标的算法。这些高效算法通常需要多一点的巧妙构思和工作来创建，但其卓越的性能往往值得付出额外的努力，尤其是当 $n$ 变得很大且算法被集成到更大的程序中时。

## 19.3.4 线性搜索的大 O

线性搜索算法在 $O(n)$ 时间内运行。此算法的最坏情况是必须检查每个元素，以确定搜索项是否存在于数组中。如果数组大小_翻倍_，算法必须执行的比较次数也_翻倍_。如果与搜索键匹配的元素恰好位于数组前部或附近，线性搜索可以提供出色的性能。但我们寻求的是在_所有_搜索中平均表现良好的算法，包括与搜索键匹配的元素位于数组末端附近的情况。

线性搜索易于编程，但与其他搜索算法相比可能较慢。如果程序需要在大型数组上执行许多搜索，最好实现一个更高效的算法，例如我们将在下一节介绍的二分搜索。

> **性能提示 19.1**
> 
> 有时最简单的算法表现不佳。它们的优点通常是易于编程、测试和调试。有时需要更复杂的算法才能实现最大性能。

## 19.4 二分搜索

二分搜索算法比线性搜索更高效，但它要求数组已排序。此算法的第一次迭代测试数组中的_中间_元素。如果这与搜索键匹配，算法结束。假设数组按_升序_排序，那么如果搜索键_小于_中间元素，它无法匹配数组后半部分中的任何元素，算法仅继续处理数组的前半部分（即，从第一个元素到但不包括中间元素）。如果搜索键大于中间元素，它无法匹配数组前半部分中的任何元素，算法仅继续处理后半部分（即，从中间元素之后的元素到最后一个元素）。每次迭代测试数组剩余部分的中间值。如果搜索键与元素不匹配，算法将消除一半的剩余元素。算法通过找到与搜索键匹配的元素或将子数组减小到零大小来结束。

## 示例

作为示例，考虑排序后的 15 元素数组

| 2 | 3 | 5 | 10 | 27 | 30 | 34 | 51 | 56 | 65 | 77 | 81 | 82 | 93 | 99 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

和搜索键 65。实现二分搜索算法的程序首先会检查 51 是否为搜索键（因为 51 是数组的中间元素）。搜索键（65）大于 51，因此忽略 51 以及数组的前半部分（所有小于 51 的元素），剩下

| 56 | 65 | 77 | 81 | 82 | 93 | 99 |
|---|---|---|---|---|---|---|

接下来，算法检查 81（数组其余部分的中间元素）是否与搜索键匹配。搜索键（65）小于 81，因此丢弃 81 以及大于 81 的元素。仅经过两次测试，算法就将要检查的值缩小到仅三个（56、65 和 77）。然后它检查 65（确实与搜索键匹配）并返回包含 65 的数组元素的索引。此算法仅需要三次比较即可确定搜索键是否与数组中的元素匹配。使用线性搜索算法将需要 10 次比较。[注：在此示例中，我们选择使用 15 个元素的数组，以便数组中始终有一个明显的中间元素。当元素数量为偶数时，数组的中间位于两个元素之间。我们实现该算法以选择这两个元素中较大的那个。]

## 19.4.1 二分搜索实现

类 BinarySearchTest（图 19.3）包含：

- 静态方法 binarySearch 用于在 int 数组中搜索指定键，
- 静态方法 remainingElements 用于显示正在搜索的数组中的剩余元素，以及
- main 用于测试方法 binarySearch。

main 方法（第 60–89 行）与图 19.2 中的 main 几乎相同。在此程序中，第 65 行创建一个 15 元素的流（Java SE 8）的随机值，将值排序为升序，然后将流的元素转换为 int 数组。请记住，二分搜索算法仅适用于已排序的数组。此程序输出的第一部分显示已排序的 int 数组。当用户指示程序搜索 18 时，程序首先测试中间元素，即 57（在我们的示例执行中由 * 指示）。搜索键小于 57，因此程序消除数组的后半部分并测试前半部分的中间元素。搜索键小于 36，因此程序消除数组的后半部分，仅剩三个元素。最后，程序检查 18（与搜索键匹配）并返回索引 1。

```java
// Fig. 19.3: BinarySearchTest.java
// Use binary search to locate an item in an array.
import java.security.SecureRandom;
import java.util.Arrays;
import java.util.Scanner;

public class BinarySearchTest {
   // perform a binary search on the data
   public static int binarySearch(int[] data, int key) {
      int low = 0; // low end of the search area
      int high = data.length - 1; // high end of the search area
      int middle = (low + high + 1) / 2; // middle element
      int location = -1; // return value; -1 if not found

      do { // loop to search for element
         // print remaining elements of array
         System.out.print(remainingElements(data, low, high));

         // output spaces for alignment
         for (int i = 0; i < middle; i++) {
            System.out.print(" ");
         }

         System.out.println(" * "); // indicate current middle

         // if the element is found at the middle
         if (key == data[middle]) { // location is the current middle
            location = middle; // location is the current middle
         }
         else if (key < data[middle]) { // middle element is too high
            high = middle - 1; // eliminate the higher half
         }
         else { // middle element is too low
            low = middle + 1; // eliminate the lower half
         }

         middle = (low + high + 1) / 2; // recalculate the middle
      } while ((low < high) && (location == -1));

      return location; // return location of search key
   }

   // method to output certain values in array
   private static String remainingElements(
      int[] data, int low, int high) {
      StringBuilder temporary = new StringBuilder();

         // append spaces for alignment
         for (int i = 0; i < low; i++) {
            temporary.append(" ");
         }
      }
}
```

图 19.3 | 使用二分搜索在数组中定位项目（输出中的 * 标记中间元素）。（第 1 部分，共 3 部分。）

