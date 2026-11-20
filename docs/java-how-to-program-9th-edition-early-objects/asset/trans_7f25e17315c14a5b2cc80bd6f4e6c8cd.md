

```
// two-argument constructor
public Card( Face cardFace, Suit cardSuit )
{
face = cardFace; // initialize face of card
suit = cardSuit; // initialize suit of card
} // end two-argument Card constructor

// return face of the card
public Face getFace()
{
return face;
} // end method getFace

// return suit of Card
public Suit getSuit()
{
return suit;
} // end method getSuit

// return String representation of Card
public String toString()
{
return String.format( "%s of %s", face, suit );
} // end method toString
} // end class Card

// class DeckOfCards declaration
public class DeckOfCards
{
private List< Card > list; // declare List that will store Cards

// set up deck of Cards and shuffle
public DeckOfCards()
{
Card[] deck = new Card[ 52 ];
int count = 0; // number of cards

// populate deck with Card objects
for ( Card.Suit suit : Card.Suit.values() )
{
for ( Card.Face face : Card.Face.values() )
{
deck[ count ] = new Card( face, suit );
++count;
} // end for
} // end for

list = Arrays.asList( deck ); // get List
Collections.shuffle( list ); // shuffle deck
} // end DeckOfCards constructor
```

```
// output deck
public void printCards()
{
    // display 52 cards in two columns
    for ( int i = 0; i < list.size(); i++ )
    System.out.printf( "%-19s%s", list.get( i ),
    ( ( i + 1 ) % 4 == 0 ) ? "\n" : "" );
} // end method printCards

public static void main( String[] args )
{
    DeckOfCards cards = new DeckOfCards();
    cards.printCards();
} // end main
} // end class DeckOfCards
```

| 梅花2 | 黑桃6 | 方块9 | 红桃10 |
| 方块3 | 梅花5 | 方块2 | 梅花7 |
| 黑桃3 | 方块6 | 梅花K | 红桃J |
| 黑桃10 | 方块K | 黑桃8 | 红桃6 |
| 梅花9 | 方块10 | 方块8 | 红桃8 |
| 梅花10 | 红桃5 | 梅花A | 红桃2 |
| 方块Q | 方块A | 梅花4 | 红桃9 |
| 黑桃A | 黑桃2 | 方块A | 方块2 |
| 方块7 | 红桃3 | 黑桃4 | 方块4 |
| 黑桃7 | 红桃K | 红桃7 | 方块5 |
| 梅花8 | 梅花3 | 梅花Q | 黑桃Q |
| 梅花6 | 黑桃9 | 红桃4 | 梅花J |
| 黑桃5 | 黑桃K | 黑桃J | 红桃Q |

图 20.10 | 使用 Collections 方法 shuffle 进行卡片洗牌和发牌。（第 3 部分，共 3 部分。）

第 55–62 行使用具有唯一花色和点数组合的卡片填充 deck 数组。Face 和 Suit 都是 Card 类的 public static 枚举类型。要在 Card 类之外使用这些枚举类型，必须将每个枚举的类型名与其所在的类名（即 Card）和点（.）分隔符限定起来。因此，第 55 行和第 57 行使用 Card.Suit 和 Card.Face 来声明 for 语句的控制变量。回顾一下，枚举类型的 values 方法返回一个包含该枚举类型所有常量的数组。第 55–62 行使用增强 for 语句构造 52 张新卡片。

洗牌发生在第 65 行，它调用 Collections 类的静态方法 shuffle 来洗牌数组中的元素。方法 shuffle 需要一个 List 参数，因此在洗牌之前，我们必须先获取数组的 List 视图。第 64 行调用 Arrays 类的静态方法 asList 来获取 deck 数组的 List 视图。

方法 printCards（第 69–75 行）以四列显示卡片牌组。在循环的每次迭代中，第 73–74 行输出一张卡片，该卡片在 19 个字符的字段中左对齐，随后根据迄今输出的卡片数量跟随一个换行符或空字符串。如果卡片数能被 4 整除，则输出换行符；否则，输出空字符串。

## 20.7.3 方法 reverse、fill、copy、max 和 min

Collections 类提供用于反转、填充和复制 List 的方法。Collections 方法 reverse 反转 List 中元素的顺序，方法 fill 用指定值覆盖 List 中的元素。fill 操作对于重新初始化 List 很有用。方法 copy 接受两个参数——目标 List 和源 List。源 List 的每个元素都会被复制到目标 List。目标 List 的长度必须至少与源 List 一样长；否则，会发生 IndexOutOfBoundsException。如果目标 List 更长，则未被覆盖的元素保持不变。

迄今为止我们看到的每个方法都作用于 List。方法 min 和 max 各自作用于任何 Collection。方法 min 返回 Collection 中最小的元素，方法 max 返回 Collection 中最大的元素。这两个方法都可以传入一个 Comparator 对象作为第二个参数，以执行对象的自定义比较，例如图 20.9 中的 TimeComparator。图 20.11 演示了方法 reverse、fill、copy、max 和 min。

```
// Fig. 20.11: Algorithms1.java
// Collections methods reverse, fill, copy, max and min.
import java.util.List;
import java.util.Arrays;
import java.util.Collections;

public class Algorithms1
{
   public static void main( String[] args )
   {
      // create and display a List< Character >
      Character[] letters = { 'P', 'C', 'c', 'M' };
      List< Character > list = Arrays.asList( letters ); // get List
      System.out.printf( "list contains: " );
      output( list );

      // reverse and display the List< Character >
      Collections.reverse( list ); // reverse order the elements
      System.out.printf( "\nAfter calling reverse, list contains: " );
      output( list );

      // create copyList from an array of 3 Characters
      Character[] lettersCopy = new Character[ 3 ];
      List< Character > copyList = Arrays.asList( lettersCopy );

      // copy the contents of list into copyList
      Collections.copy( copyList, list );
      System.out.printf( "\nAfter calling copy, copyList contains: " );
      output( copyList );

      // fill list with Rs
      Collections.fill( list, 'R' );
      System.out.printf( "\nAfter calling fill, list contains: " );
      output( list );
   } // end main

   // output List information
   private static void output( List< Character > listRef )
   {
      System.out.print( "The list is: " );
      for ( Character element : listRef )
         System.out.printf( "%s ", element );

      System.out.printf( "\nMax: %s", Collections.max( listRef ) );
      System.out.printf( " Min: %s\n", Collections.min( listRef ) );
   } // end method output

} // end class Algorithms1
```

list 包含：
列表是：P C M
最大值：P 最小值：C

调用 reverse 后，list 包含：
列表是：M C P
最大值：P 最小值：C

复制后，copyList 包含：
列表是：M C P
最大值：P 最小值：C

调用 fill 后，list 包含：
列表是：R R R
最大值：R 最小值：R

图 20.11 | Collections 方法 reverse、fill、copy、max 和 min。（第 2 部分，共 2 部分。）

第 13 行创建 List<Character> 变量 list，并使用 Character 数组 letters 的 List 视图对其进行初始化。第 14–15 行输出 List 的当前内容。第 18 行调用 Collections 方法 reverse 来反转列表的顺序。方法 reverse 接受一个 List 参数。由于 list 是数组 letters 的 List 视图，因此数组的元素现在处于反转顺序。反转后的内容在第 19–20 行输出。第 27 行使用 Collections 方法 copy 将 list 的元素复制到 copyList。对 copyList 的更改不会更改 letters，因为 copyList 是一个独立的 List，不是数组 letters 的 List 视图。方法 copy 要求两个 List 参数——目标 List 和源 List。第 32 行调用 Collections 方法 fill 将字符 'R' 放入 list 的每个元素中。由于 list 是数组 letters 的 List 视图，此操作将 letters 中的每个元素更改为 'R'。方法 fill 要求第一个参数为 List，第二个参数为对象——在此例中，该对象是字符 'R' 的装箱版本。第 45–46 行分别调用 Collections 方法 max 和 min 来查找 Collection 中最大和最小的元素。回顾一下，接口 List 扩展接口 Collection，因此 List 是一个 Collection。

## 20.7.4 方法 binarySearch

在第 19.2.2 节中，我们学习了高速二分查找算法。该算法作为 Java 集合框架中的静态 Collections 方法 binarySearch 内置，用于在列表（例如 LinkedList 或 ArrayList）中定位对象。如果找到对象，则返回其索引。如果未找到对象，binarySearch 返回一个负数

