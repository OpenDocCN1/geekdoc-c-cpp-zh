

```
43 // remove colors specified in collection2 from collection1
44 private static void removeColors(Collection<String> collection1,
45 Collection<String> collection2) {
46 // get iterator
47 Iterator<String> iterator = collection1.iterator();
48
49 // loop while collection has items
50 while (iterator.hasNext()) {
51 if (collection2.contains(iterator.next())) {
52 iterator.remove(); // remove current element
53 }
54 }
55 }
56 }
57 }
```

```
ArrayList:
MAGENTA RED WHITE BLUE CYAN

ArrayList after calling removeColors:
MAGENTA CYAN
```

**图 16.2** | 通过 ArrayList 对象演示 Collection 接口。（第 2 部分，共 2 部分）

第 11 行和第 19 行声明并初始化 String 数组 colors 和 removeColors，第 12 行和第 20 行创建 ArrayList<String> 对象，并将其引用分别赋给 List<String> 变量 list 和 removeList。回顾一下，ArrayList 是一个泛型类，因此我们可以指定类型参数（本例中为 String）来指示每个列表中元素的类型。因为你在编译时指定要在集合中存储的类型，泛型集合提供编译时类型安全性，使编译器能够捕获使用无效类型的尝试。例如，你不能将 Employees 存储在 String 的集合中。

第 14–16 行使用数组 colors 中的 String 填充 list，第 22–24 行使用数组 removeColors 中的 String 通过 List 方法 add 填充 removeList，该方法将元素添加到 List 的末尾。第 29–31 行输出 list 的每个元素。第 29 行调用 List 方法 size 来获取 ArrayList 中元素的数量。第 30 行使用 List 方法 get 来检索单个元素值。第 29–31 行也可以使用增强 for 语句。

第 34 行调用方法 removeColors（第 45–56 行），将 list 和 removeList 作为参数传递。方法 removeColors 从 list 的 String 中删除 removeList 中的 String。第 39–41 行在 removeColors 完成任务后打印 list 的元素。方法 removeColors 声明两个 Collection<String> 参数（第 45–46 行）——任何两个包含 String 的集合都可以作为参数传递。该方法通过 Iterator 访问第一个集合（collection1）的元素。第 48 行调用 Collection 方法 iterator 来获取集合的 Iterator。接口 Collection 和 Iterator 是泛型类型。循环继续条件（第 51 行）调用 Iterator 方法 hasNext 来确定是否有更多元素可供迭代。如果存在另一个元素，方法 hasNext 返回 true，否则返回 false。第 52 行的 if 条件调用 Iterator 方法 next 来获取下一个元素的引用，然后使用第二个集合（collection2）的方法 contains 来确定 collection2 是否包含 next 返回的元素。如果是，第 53 行调用 Iterator 方法 remove 从集合 collection1 中删除该元素。

> **常见编程错误 16.1**
> 如果在为集合创建迭代器后，通过集合的某个方法修改了该集合，则迭代器立即变得无效——使用迭代器执行的任何操作都会立即失败并抛出 ConcurrentModificationException。因此，迭代器被称为“快速失败”。快速失败迭代器有助于确保可修改的集合不会同时被两个或多个线程操作，这可能会损坏集合。在第 23 章“并发”中，你将学习可由多个并发线程安全操作的并发集合（包 java.util.concurrent）。

> **软件工程观察 16.3**
> 我们在本示例中通过 List 变量引用 ArrayList。这使我们的代码更加灵活且更易于修改——如果我们后来确定 LinkedList 更合适，只需修改创建 ArrayList 对象的行（第 12 行和第 20 行）。一般来说，当你创建集合对象时，应使用相应集合接口类型的变量来引用该对象。同样，将方法 removeColors 实现为接收 Collection 引用，使该方法可以用于任何实现 Collection 接口的集合。

### 使用 <> 符号进行类型推断

第 12 行和第 20 行在初始化语句的左右两侧指定了 ArrayList 中存储的类型（即 String）。你也可以在声明和创建泛型类型变量及对象的语句中使用带 <> 的类型推断（即菱形符号）。例如，第 12 行可以写成：

```java
List<String> list = new ArrayList<>();
```

在这种情况下，Java 使用声明左侧尖括号中的类型（即 String）作为声明右侧创建的 ArrayList 中存储的类型。我们将在本章剩余示例中使用此语法。

## 16.6.2 LinkedList

图 16.3 演示了对 LinkedList 进行的各种操作。程序创建两个 String 类型的 LinkedList。一个列表的元素被添加到另一个列表中。然后将所有 String 转换为大写，并删除一系列元素。

```java
// Fig. 16.3: ListTest.java
// Lists, LinkedLists and ListIterators.
import java.util.List;
import java.util.LinkedList;
import java.util.ListIterator;

public class ListTest {
   public static void main(String[] args) {
```

图 16.3 | 列表、链表和列表迭代器。（第 1 部分，共 3 部分）

```java
// add colors elements to list1
String[] colors =
{"black", "yellow", "green", "blue", "violet", "silver"};
List<String> list1 = new LinkedList<>();

for (String color : colors) {
list1.add(color);
}

// add colors2 elements to list2
String[] colors2 =
{"gold", "white", "brown", "blue", "gray", "silver"};
List<String> list2 = new LinkedList<>();

for (String color : colors2) {
list2.add(color);
}

list1.addAll(list2); // concatenate lists
list2 = null; // release resources
printList(list1); // print list1 elements

convertToUppercaseStrings(list1); // convert to uppercase string
printList(list1); // print list1 elements

System.out.print("Deleting elements 4 to 6...");
removeItems(list1, 4, 7); // remove items 4-6 from list
printList(list1); // print list1 elements
printReversedList(list1); // print list in reverse order
}

// output List contents
private static void printList(List<String> list) {
System.out.printf("%nlist:%n");

for (String color : list) {
System.out.printf("%s ", color);
}

System.out.println();
}

// locate String objects and convert to uppercase
private static void convertToUppercaseStrings(List<String> list) {
ListIterator<String> iterator = list.listIterator();

while (iterator.hasNext()) {
String color = iterator.next(); // get item
iterator.set(color.toUpperCase()); // convert to upper case
}
}
```

图 16.3 | 列表、链表和列表迭代器。（第 2 部分，共 3 部分）

```java
// obtain sublist and use clear method to delete sublist items
private static void removeItems(List<String> list,
   int start, int end) {
   list.subList(start, end).clear(); // remove items
}

// print reversed list
private static void printReversedList(List<String> list) {
   ListIterator<String> iterator = list.listIterator(list.size());

   System.out.printf("%nReversed List:%n");

// print list in reverse order
while (iterator.hasPrevious()) {
   System.out.printf("%s ", iterator.previous());
}
}
}
```

```
list:
black yellow green blue violet silver gold white brown blue gray silver
List: BLACK YELLOW GREEN BLUE VIOLET SILVER GOLD WHITE BROWN BLUE GRAY SILVER
Deleting elements 4 to 6...
list:
BLACK YELLOW GREEN BLUE WHITE BROWN BLUE GRAY SILVER
Reversed List:
SILVER GRAY BLUE BROWN WHITE BLUE GREEN YELLOW BLACK
```

图 16.3 | 列表、链表和列表迭代器。（第 3 部分，共 3 部分）。

第 12 行和第 21 行创建 String 类型的 LinkedList list1 和 list2。LinkedList 是
一个具有一个类型参数的泛型类，在本示例中我们为其指定类型参数 String。
第 14–16 行和第 23–25 行调用 List 方法 add，将数组 colors 和 colors2 中的元素
分别追加到 list1 和 list2 的末尾。

第 27 行调用列表方法 addAll 将 list2 的所有元素追加到 list1 的末尾。
第 28 行将 list2 设置为 null，因为不再需要 list2。第 29 行调用方法
printLists（第 41–49 行）以输出 list1 的内容。第 31 行调用方法
convertToUppercaseStrings（第 52–59 行）将每个 String 元素转换为大写，
然后第 32 行再次调用 printList 以显示修改后的 String。第 35 行调用方法
removeItems（第 62–65 行）以删除列表中从索引 4 开始但不包括索引 7 的元素范围。第 37 行调用方法
printReversedList（第 68–77 行）以按逆序打印列表。

### 方法 convertToUppercaseStrings

方法 convertToUppercaseStrings（第 52–59 行）将其 List 参数中的小写 String 元素
更改为大写 String。第 53 行调用列表方法 listIterator 以
获取列表的双向迭代器（即，可以向前或向后遍历列表的迭代器）。

