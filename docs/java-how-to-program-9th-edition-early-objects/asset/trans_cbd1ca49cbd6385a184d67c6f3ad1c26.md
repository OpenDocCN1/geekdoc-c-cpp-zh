

```java
public static void main( String[] args )
{
   // create object to perform selection sort
   SelectionSort sortArray = new SelectionSort( 10 );

   System.out.println( "Unsorted array:" );
   System.out.println( sortArray + "\n" ); // print unsorted array

   sortArray.sort(); // sort array

   System.out.println( "Sorted array:" );
   System.out.println( sortArray ); // print sorted array
} // end main
} // end class SelectionSortTest
```

```
Unsorted array:
[61, 87, 80, 58, 40, 50, 20, 13, 71, 45]

after pass 1: 13 87 80 58 40 50 20 61* 71 45
--
after pass 2: 13 20 80 58 40 50 50 87* 61 71 45
--
after pass 3: 13 20 40 58 80* 50 87 61 71 45
--
after pass 4: 13 20 40 45 58 50 87 61 71 58*
--
after pass 5: 13 20 40 45 50 80* 87 61 71 58
--
after pass 6: 13 20 40 45 50 58 87 61 71 80*
--
after pass 6: 13 20 40 45 50 58 87 61 71 80*
--
after pass 7: 13 20 40 45 50 58 61 87* 71 80
--
after pass 8: 13 20 40 45 50 58 61 71 87* 80
--
after pass 9: 13 20 40 45 50 58 61 71 80 87*
--
Sorted array:
[13, 20, 40, 45, 50, 58, 61, 71, 80, 87]
```

图 19.7 | 测试选择排序类。（第 2 部分，共 2 部分。）

## 选择排序的效率

选择排序算法的运行时间为 O(n^2)。图 19.6 中第 23–40 行的 sort 方法实现了选择排序算法，包含两个循环。外层 for 循环（第 28–39 行）遍历数组中的前 n – 1 个元素，将剩余最小的项交换到其排序位置。内层 for 循环（第 33–35 行）遍历剩余数组中的每个项，查找最小元素。该循环在外层循环的第一次迭代中执行 n - 1 次，第二次迭代中执行 n - 2 次，然后是 n - 3、……、3、2、1。该内层循环总共将迭代 n(n - 1)/2 或 (n^2 - n)/2 次。在 Big O 表示法中，较小的项会被舍弃，常数会被忽略，最终得出的 Big O 为 O(n^2)。

### 19.3.2 插入排序

插入排序是另一种简单但低效的排序算法。该算法的第一次迭代取数组中的第二个元素，如果它小于第一个元素，则与第一个元素交换。第二次迭代查看第三个元素，并将其相对于前两个元素插入到正确位置，使所有三个元素都有序。在该算法的第 i 次迭代时，原始数组中的前 i 个元素将被排序。

以以下数组为例。[注：此数组与选择排序和归并排序讨论中使用的数组相同。]

![](img/7bdfb16b216e105fe58410de9f72b932_851_0.png)

实现插入排序算法的程序首先会查看数组的前两个元素，34 和 56。它们已经有序，因此程序继续。（如果它们无序，程序会交换它们。）

在下一次迭代中，程序查看第三个值，4。该值小于 56，因此程序将 4 存储在临时变量中，并将 56 向右移动一个元素。然后程序检查并确定 4 小于 34，因此将 34 向右移动一个元素。程序现在已到达数组开头，因此将 4 放在第 0 个元素中。数组现在为

![](img/7bdfb16b216e105fe58410de9f72b932_851_1.png)

在下一次迭代中，程序将 10 存储在临时变量中。然后它将 10 与 56 进行比较，并将 56 向右移动一个元素，因为它大于 10。程序接着将 10 与 34 进行比较，将 34 向右移动一个元素。当程序将 10 与 4 进行比较时，它观察到 10 大于 4，并将 10 放在元素 1 中。数组现在为

![](img/7bdfb16b216e105fe58410de9f72b932_851_2.png)

使用此算法，在第 i 次迭代时，原始数组的前 i 个元素已排序，但它们可能不在最终位置——较小的值可能位于数组的后面。图 19.8 声明了 InsertionSort 类。第 23–47 行声明 sort 方法。第 25 行声明变量 insert，用于保存在移动其他元素时要插入的元素。第 28–46 行遍历数组中的 data.length - 1 个项。在每次迭代中，第 31 行将要插入到数组已排序部分的元素的值存储在 insert 中。第 34 行声明并初始化变量 moveItem，用于跟踪插入元素的位置。第 37–42 行循环以定位元素应插入的正确位置。该循环将在程序到达数组前端或遇到小于要插入值的元素时终止。第 40 行将元素向右移动，第 41 行递减插入下一个元素的位置。循环结束后，第 44 行将元素插入到位。图 19.9 与图 19.7 相同，只是它创建并使用一个 InsertionSort 对象。该程序的输出使用短划线来指示每次遍历后已排序的数组部分。星号放置在本次遍历中已就位的元素旁边。

```java
1 // Fig. 19.8: InsertionSort.java
2 // Class that creates an array filled with random integers.
3 // Provides a method to sort the array with insertion sort.
4 import java.util.Arrays;
5 import java.util.Random;
6
7 public class InsertionSort
8 {
9 private int[] data; // array of values
10 private static final Random generator = new Random();
11
12 // create array of given size and fill with random integers
13 public InsertionSort( int size )
14 {
15 data = new int[ size ]; // create space for array
16
17 // fill array with random ints in range 10-99
18 for ( int i = 0; i < size; i++ )
19 data[ i ] = 10 + generator.nextInt( 90 );
20 } // end InsertionSort constructor
21
22 // sort array using insertion sort
23 public void sort()
24 {
25 int insert; // temporary variable to hold element to insert
26
27 // loop over data.length - 1 elements
28 for ( int next = 1; next < data.length; next++ )
29 {
30 // store value in current element
31 insert = data[ next ];
32
33 // initialize location to place element
34 int moveItem = next;
35
36 // search for place to put current element
37 while ( moveItem > 0 && data[ moveItem - 1 ] > insert )
38 {
39 // shift element right one slot
40 data[ moveItem ] = data[ moveItem - 1 ];
41
42 moveItem--;
43 } // end while
44
45 data[ moveItem ] = insert; // place inserted element
46 printPass( next, moveItem ); // output pass of algorithm
47 } // end for
48 } // end method sort
49
50 // print a pass of the algorithm
51 public void printPass( int pass, int index )
52 {
```

图 19.8 | 创建填充随机整数数组的类。提供使用插入排序对数组进行排序的方法。（第 1 部分，共 2 部分。）

```java
52 System.out.print( String.format( "after pass %2d: ", pass ) );
53
54 // output elements till swapped item
55 for ( int i = 0; i < index; i++ )
56 System.out.print( data[ i ] + " " );
57
58 System.out.print( data[ index ] + " * " ); // indicate swap
59
60 // finish outputting array
61 for ( int i = index + 1; i < data.length; i++ )
62 System.out.print( data[ i ] + " " );
63
64 System.out.print( "\n" ); // for alignment
65
66 // indicate amount of array that is sorted
67 for ( int i = 0; i <= pass; i++ )
68 System.out.print( "- " );
69 System.out.println( "\n" ); // add endline
70 } // end outputPrintPass
71
72 // method to output values in array
73 public String toString()
74 {
75 return Arrays.toString( data );
76 } // end method toString
77 } // end class InsertionSort
```

图 19.8 | 创建填充随机整数数组的类。提供使用插入排序对数组进行排序的方法。（第 2 部分，共 2 部分。）

```java
1 // Fig. 19.9: InsertionSortTest.java
2 // Testing the insertion sort class.
3
4 public class InsertionSortTest
5 {
6 public static void main( String[] args )
7 {
8 // create object to perform insertion sort
9 InsertionSort sortArray = new InsertionSort( 10 );
10
11 System.out.println( "Unsorted array:" ); // print unsorted array
12 System.out.println( sortArray + "\n" ); // print unsorted array
13
14 sortArray.sort(); // sort array
15
16 System.out.println( "Sorted array:" );
17 System.out.println( sortArray ); // print sorted array
18 } // end main
19 } // end class InsertionSortTest
```

图 19.9 | 测试插入排序类。（第 1 部分，共 2 部分。）

