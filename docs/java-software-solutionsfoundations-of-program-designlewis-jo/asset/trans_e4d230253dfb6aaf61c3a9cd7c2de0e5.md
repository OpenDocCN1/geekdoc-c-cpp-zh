

![](img/1efaab5d34a978460f04ec9facb45c1a_538_0.png)

## 清单 10.11

```java
//********************************************************************
//  PhoneList2.java       Author: Lewis/Loftus
//
//  Driver for testing searching algorithms.
//********************************************************************

public class PhoneList2
{
   //  Creates an array of Contact objects, sorts them, then prints
   //  them.
   public static void main (String[] args)
   {
      Contact test, found;
      Contact[] friends = new Contact[8];

      friends[0] = new Contact ("John", "Smith", "610-555-7384");
      friends[1] = new Contact ("Sarah", "Barnes", "215-555-3827");
      friends[2] = new Contact ("Mark", "Riley", "733-555-2969");
      friends[3] = new Contact ("Laura", "Getz", "663-555-3984");
      friends[4] = new Contact ("Larry", "Smith", "464-555-3489");
      friends[5] = new Contact ("Frank", "Phelps", "322-555-2284");
      friends[6] = new Contact ("Mario", "Guzman", "804-555-9066");
      friends[7] = new Contact ("Marsha", "Grant", "243-555-2837");

      test = new Contact ("Frank", "Phelps", "");
      found = (Contact) Searching.linearSearch(friends, test);
      if (found != null)
         System.out.println ("Found: " + found);
      else
         System.out.println ("The contact was not found.");
      System.out.println ();
      Sorting.selectionSort(friends);
      test = new Contact ("Mario", "Guzman", "");
      found = (Contact) Searching.binarySearch(friends, test);
      if (found != null)
          System.out.println ("Found: " + found);
      else
          System.out.println ("The contact was not found.");
   }
}
```

## 输出

| 找到：Phelps, Frank | 322-555-2284 |
| 找到：Guzman, Mario | 804-555-9066 |

清单 10.12 展示了 Searching 类。它包含两个静态搜索算法。

在 linearSearch 方法中，while 循环遍历数组的元素，直到找到目标或到达数组末尾时终止。布尔变量 found 初始化为 false，仅在找到目标元素时才更改为 true。

请注意，在得出目标不存在于数组中的结论之前，我们必须检查每个元素。平均而言，线性搜索方法在找到存在于数组中的目标之前，将浏览一半的数据。

linearSearch 方法的实现是为了处理 Comparable 对象的数组。然而，对于仅依赖 equals 方法的此算法来说，该限制并非必要。

## 二分查找

如果数组中的元素已排序（无论是升序还是降序），那么我们的搜索方法可以比线性搜索算法高效得多。二分查找通过利用搜索池是有序的这一事实，在每次比较时排除大部分搜索池。

## 清单 10.12

```java
/////////////////////////////////////////////////
// Searching.java       Author: Lewis/Loftus
// Demonstrates the linear search and binary search algorithms.
/////////////////////////////////////////////////
public class Searching
{
// Searches the specified array of objects for the target using
// a linear search. Returns a reference to the target object from
// the array if found, and null otherwise.
/////////////////////////////////////////////////
public static Comparable linearSearch (Comparable[] list,
                                       Comparable target)
{
   int index = 0;
   boolean found = false;

   while (!found && index < list.length)
   {
      if (list[index].compareTo(target) == 0)
         found = true;
      else
         index++;
   }

   if (found)
      return list[index];
   else
      return null;
}

// Searches the specified array of objects for the target using
// a binary search. Assumes the array is already sorted in
// ascending order when it is passed in. Returns a reference to
// the target object from the array if found, and null otherwise.
/////////////////////////////////////////////////
public static Comparable binarySearch (Comparable[] list,
                                       Comparable target)
{
   int min=0, max=list.length-1, mid=0;
   boolean found = false;

   while (!found && min <= max)
   {
       mid = (min+max) / 2;
       if (list[mid].compareTo(target) == 0)
           found = true;
       else
       {
           if (target.compareTo(list[mid]) < 0)
               max = mid-1;
           else
               min = mid+1;
       }
   }
   if (found)
       return list[mid];
   else
       return null;
}
```

考虑以下整数的已排序数组：

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 10 | 12 | 18 | 22 | 31 | 34 | 40 | 46 | 59 | 67 | 69 | 72 | 82 | 84 | 98 |

假设我们要确定数字 67 是否在此列表中。最初，目标可能在列表中的任何位置，或者根本不存在。也就是说，起初，搜索池中的所有项目都是可行的候选项。

与在一端或另一端开始搜索不同，二分查找从已排序列表的中间开始。如果在该中间元素处未找到目标元素，则搜索继续。此列表的中间元素是 46，它不是我们的目标，因此我们必须继续搜索。但是，由于列表已排序，我们知道如果 67 在列表中，它将位于数组的后半部分。较低索引处的所有值都小于 46。因此，经过一次比较后，我们已将一半的数据排除在考虑之外，剩下以下可行的候选项：

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 10 | 12 | 18 | 22 | 31 | 34 | 40 | 46 | 59 | 67 | 69 | 72 | 82 | 84 | 98 |

要搜索剩余的候选项，我们再次检查“中间”元素。中间元素是 72，因此我们仍未找到目标。但是，我们再次可以排除一半的可行候选项（大于 72 的那些），剩下：

**可行的候选项**

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 10 | 12 | 18 | 22 | 31 | 34 | 40 | 46 | 59 | 67 | 69 | 72 | 82 | 84 | 98 |

再次采用相同的方法，我们选择中间元素 67，并找到了我们要查找的元素。如果它不是我们的目标，我们将继续此过程，直到找到该值或排除所有可能的数据。

每次比较时，二分查找会排除大约一半的剩余待搜索数据（它也会排除中间元素）。也就是说，二分查找在第一次比较时排除一半的数据，在第二次比较时再排除四分之一的数据，在第三次比较时再排除八分之一的数据，以此类推。二分查找方法如图 10.5 所示。

Searching 类中的 binarySearch 方法通过循环执行二分查找，直到找到目标元素或可行候选项减少到零。使用两个整数索引 min 和 max 来定义数组中仍被视为可行的部分。当 min 大于 max 时，则可行候选项已耗尽。

在循环的每次迭代中，中点是通过将 min 和 max 的和除以二来计算的。如果当前有偶数个可行候选项，因此有两个“中间”值，则此计算会丢弃小数余数并选择两者中的第一个。

如果未找到目标元素，则会修改 min 或 max 的值以排除适当的一半可行候选项。然后搜索继续。

![](img/1efaab5d34a978460f04ec9facb45c1a_542_0.png)

## 搜索算法比较

就搜索算法而言，毫无疑问二分查找方法远比线性搜索高效。但是，二分查找要求数据已排序。因此，再次强调，要选择的算法取决于具体情况。

如果保持数据有序相对容易，或者将进行大量搜索，那么使用二分查找可能更合适。另一方面，线性搜索实现非常简单，当长期效率不是问题时，它可能是最佳选择。

## 自测问题（答案见附录 N）

**SR 10.17** 鉴于以下数字列表，线性搜索算法将检查列表中的多少个元素，以确定每个指示的目标元素是否在列表中？

15 21 4 17 8 27 1 22 43 57 25 7 53 12 16

- a. 17
- b. 15
- c. 16
- d. 45

**SR 10.18** 描述二分查找的一般概念。

**SR 10.19** 鉴于以下数字列表，二分查找算法将检查列表中的多少个元素，以确定每个指示的目标元素是否在列表中？

1 4 7 8 12 15 16 17 21 22 25 27 43 53 57

- a. 17
- b. 15
- c. 57
- d. 45

## 10.6 为多态性设计

在本书中，我们一直在不断完善良好软件设计背后的概念。对于面向对象软件的每个方面，我们都应该有意识且谨慎地做出决策，以构建结构良好、灵活且优雅的代码。我们希望定义适当的类和对象，并具备适当的封装性。我们希望定义类和对象之间适当的关系，包括在可能时利用继承的强大特性。现在，我们可以将多态性加入到思考软件设计的智力工具集中。

