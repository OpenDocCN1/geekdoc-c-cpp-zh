

```java
// set up deck of Cards and shuffle
public DeckOfCards() {
Card[] deck = new Card[52];
int count = 0; // number of cards

// populate deck with Card objects
for (Card.Suit suit : Card.Suit.values()) {
for (Card.Face face : Card.Face.values()) {
deck[count] = new Card(face, suit);
++count;
}
}
}

list = Arrays.asList(deck); // get list
Collections.shuffle(list); // shuffle deck
}

// output deck
public void printCards() {
// display 52 cards in four columns
for (int i = 0; i < list.size(); i++) {
System.out.printf("%-19s%1s", list.get(i),
((i + 1) % 4 == 0) ? System.lineSeparator() : "");
}
}

public static void main(String[] args) {
DeckOfCards cards = new DeckOfCards();
cards.printCards();
}
}
```

| 梅花 2 | 黑桃 6 | 方块 9 | 红桃 10 |
| --- | --- | --- | --- |
| 方块 3 | 梅花 5 | 方块 2 | 梅花 7 |
| 黑桃 3 | 方块 6 | 梅花 K | 红桃 J |
| 黑桃 10 | 方块 K | 黑桃 8 | 红桃 6 |
| 梅花 9 | 方块 10 | 方块 8 | 红桃 8 |
| 梅花 10 | 红桃 5 | 梅花 A | 红桃 2 |
| 方块 Q | 方块 A | 梅花 4 | 红桃 9 |
| 黑桃 A | 黑桃 A | 梅花 A | 方块 3 |
| 方块 7 | 红桃 3 | 红桃 7 | 方块 5 |
| 梅花 8 | 梅花 3 | 梅花 Q | 黑桃 Q |
| 梅花 6 | 黑桃 9 | 红桃 4 | 梅花 J |
| 黑桃 5 | 黑桃 K | 黑桃 J | 红桃 Q |

图 16.10 使用 Collections 方法 shuffle 进行卡片洗牌和发牌。（第 2 部分，共 2 部分。）

第 44–49 行使用具有唯一花色和点数组合的卡片填充 deck 数组。Face 和 Suit 都是类 Card 的 public static 枚举类型。要在类 Card 外部使用这些枚举类型，必须用枚举所在的类名（即 Card）和点（.）分隔符来限定每个枚举的类型名。因此，第 44 行和第 45 行使用 Card.Suit 和 Card.Face 来声明 for 语句的控制变量。回顾一下，枚举类型的方法 values 返回一个包含该枚举类型所有常量的数组。第 44–49 行使用增强 for 语句来构造 52 张新卡片。洗牌在第 52 行发生，该行调用静态 Collections 方法 shuffle 来洗牌。方法 shuffle 需要一个 List 参数，因此在洗牌之前，我们必须先获取数组的 List 视图。第 51 行调用类 Arrays 的静态方法 asList 来获取 deck 数组的 List 视图。

方法 printCards（第 56–62 行）以四列显示卡片牌组。在循环的每次迭代中，第 59–60 行根据迄今输出的卡片数量，在一个 19 字符宽的左对齐字段中输出一张卡片，后面跟一个换行符或空字符串。如果卡片数能被 4 整除，则输出换行符；否则，输出空字符串。请注意，第 60 行使用 System 方法 lineSeparator 获取与平台无关的换行符，以便在每四张卡片后输出。

## 16.7.3 方法 reverse、fill、copy、max 和 min

类 Collections 提供用于反转、填充和复制 List 的方法。Collections 方法 reverse 反转 List 中元素的顺序，方法 fill 用指定值覆盖 List 中的元素。fill 操作对于重新初始化 List 很有用。方法 copy 接受两个参数——目标 List 和源 List。源 List 中的每个元素都会被复制到目标 List。目标 List 的长度必须至少和源 List 一样长；否则，会发生 IndexOutOfBoundsException。如果目标 List 更长，则未被覆盖的元素保持不变。

迄今我们看到的每个方法都作用于 List。方法 min 和 max 各自作用于任何 Collection。方法 min 返回 Collection 中最小的元素，方法 max 返回 Collection 中最大的元素。这两个方法都可以传入一个 Comparator 对象作为第二个参数，以便对对象执行自定义比较，例如图 16.9 中的 TimeComparator。图 16.11 演示了方法 reverse、fill、copy、max 和 min。

```java
// Fig. 16.11: Algorithms1.java
// Collections methods reverse, fill, copy, max and min.
import java.util.List;
import java.util.Arrays;
import java.util.Collections;

public class Algorithms1 {
public static void main(String[] args) {
// create and display a List<Character>
Character[] letters = {'P', 'C', 'M'}; // get list
List<Character> list = Arrays.asList(letters); // get list
System.out.println("list contains: ");
output(list);

// reverse and display the List<Character>
Collections.reverse(list); // reverse order the elements
System.out.printf("%nAfter calling reverse, list contains:%n");
output(list);
}

// create copyList from an array of 3 Characters
Character[] lettersCopy = new Character[3];
List<Character> copyList = Arrays.asList(lettersCopy);

// copy the contents of list into copyList
Collections.copy(copyList, list);
System.out.printf("%nAfter copying, copyList contains:%n");
output(list);

// fill list with Rs
Collections.fill(list, 'R');
System.out.printf("%nAfter calling fill, list contains:%n");
output(list);

// output List information
private static void output(List<Character> listRef) {
    System.out.print("The list is: ");

    for (Character element : listRef) {
        System.out.printf("%s ", element);
    }

    System.out.printf("%nMax: %s%n", Collections.max(listRef));
    System.out.printf(" Min: %s%n", Collections.min(listRef));
}
}
```

```
list contains:
The list is: P C M
Max: P Min: C

After calling reverse, list contains:
The list is: M C P
Max: P Min: C

After copying, copyList contains:
The list is: M C P
Max: P Min: C

After calling fill, list contains:
The list is: R R R
Max: R Min: R
```

图 16.11 | Collections 方法 reverse、fill、copy、max 和 min。（第 2 部分，共 2 部分。）

第 11 行创建 List<Character> 变量 list，并使用 Character 数组 letters 的 List 视图对其进行初始化。第 12–13 行输出列表的当前内容。第 16 行调用 Collections 方法 reverse 来反转 list 的顺序。方法 reverse 接受一个 List 参数。由于 list 是数组 letters 的 List 视图，因此数组的元素现在处于反转顺序。反转后的内容在第 17–18 行输出。第 25 行使用 Collections 方法 copy 将 list 的元素复制到 copyList。对 copyList 的更改不会更改 letters，因为 copyList 是一个独立的 List，而不是数组 letters 的 List 视图。方法 copy 要求两个 List 参数——目标 List 和源 List。第 30 行调用 Collections 方法 fill，将字符 'R' 放入每个 List 元素中。由于 List 是数组 letters 的 List 视图，此操作将 letters 中的每个元素更改为 'R'。方法 fill 要求第一个参数为 List，第二个参数为 List 元素类型的对象——在此例中，该对象是 'R' 的装箱 Character 版本。方法 output 中的第 43–44 行分别调用 Collections 方法 max 和 min 来查找 Collection 中最大和最小的元素。回顾一下，接口 List 扩展接口 Collection，因此 List 是一个 Collection。

## 16.7.4 方法 binarySearch

高速二分查找算法（我们将在第 19.4 节中详细讨论）作为静态 Collections 方法 binarySearch 内置于 Java 集合框架中。该方法在 List（例如，链表或 ArrayList）中定位一个对象。如果找到该对象，则返回其索引。如果未找到该对象，binarySearch 返回一个负值。方法 binarySearch 通过先计算插入点并使其符号为负来确定这个负值。然后，binarySearch 从插入点减去 1 以获得返回值，这保证了方法 binarySearch 当且仅当找到对象时才返回正数（= 0）。如果列表中有多个元素与搜索键匹配，则无法保证先定位哪一个。图 16.12 使用方法 binarySearch 在 ArrayList 中搜索一系列字符串。

```java
// Fig. 16.12: BinarySearchTest.java
// Collections method binarySearch.
import java.util.List;
import java.util.Arrays;
import java.util.Collections;

import java.util.ArrayList;

public class BinarySearchTest {
   public static void main(String[] args) {
      // create an ArrayList<String> from the contents of colors array
      String[] colors = { "red", "white", "blue", "black", "yellow",
         "purple", "tan", "pink" };
      List<String> list = new ArrayList<>(Arrays.asList(colors));

      Collections.sort(list); // sort the ArrayList
      System.out.printf("Sorted ArrayList: %s%n", list);

      // search for various values
      printSearchResults(list, "black");
      printSearchResults(list, "red");
      printSearchResults(list, "pink"); // below lowest
      printSearchResults(list, "aqua"); // does not exist
      printSearchResults(list, "gray"); // does not exist
      printSearchResults(list, "tea"); // does not exist
   }
}
```

