

## 20.4 自动装箱和自动拆箱

在Java SE 5之前，如果你想将基本类型值插入数据结构，必须先创建相应包装类的新对象，然后将其插入集合中。同样，如果你想从集合中检索包装类对象并操作其基本类型值，必须调用对象的方法来获取其对应的基本类型值。例如，假设你想将一个int添加到仅存储Integer对象引用的数组中。在Java SE 5之前，你需要在将整数添加到数组前先将int值“装箱”到Integer对象中，并需要“拆箱”int值才能从数组中检索它，如下所示

```
Integer[] integerArray = new Integer[ 5 ]; // create integerArray
// assign Integer 10 to integerArray[ 0 ]
integerArray[ 0 ] = new Integer( 10 );
// get int value of Integer
int value = integerArray[ 0 ].intValue();
```

请注意，int基本类型值10用于初始化Integer对象。这能达到预期结果，但需要额外代码且显得笨拙。然后我们需要调用Integer类的intValue方法来获取Integer对象中的int值。

Java SE 5引入了两种新的转换——装箱转换和拆箱转换——以简化基本类型值与包装类对象之间的转换，无需程序员编写额外代码。装箱转换将基本类型的值转换为相应包装类的对象。拆箱转换将包装类的对象转换为相应基本类型的值。这些转换可以自动执行（称为自动装箱和自动拆箱）。例如，前面的语句可以重写为

```
Integer[] integerArray = new Integer[ 5 ]; // create integerArray
integerArray[ 0 ] = 10; // assign Integer 10 to integerArray[ 0 ]
int value = integerArray[ 0 ]; // get int value of Integer
```

在这种情况下，当将int值（10）赋给integerArray[ 0 ]时会发生自动装箱，因为integerArray存储的是Integer对象的引用，而不是int值。当将integerArray[ 0 ]赋给int变量value时会发生自动拆箱，因为变量value存储的是int值，而不是Integer对象的引用。装箱转换也发生在条件中，条件可以求值为基本类型boolean或Boolean对象。第20–22章中的许多示例使用这些转换将基本类型值存储到数据结构中并从中检索它们。

## 20.5 接口Collection和类Collections

接口Collection是集合层次结构中的根接口，接口Set、Queue和List均派生自它。接口Set定义不包含重复元素的集合。接口Queue定义表示等待队列的集合——通常，插入操作在队列尾部进行，删除操作在队列头部进行，尽管可以指定其他顺序。我们将在第20.9–20.10节讨论Queue和Set。接口Collection包含批量操作（即对整个集合执行的操作），用于添加、清除和比较集合中的对象（或元素）。Collection还可以转换为数组。此外，接口Collection提供一个返回**Iterator**对象的方法，该对象允许程序遍历集合并在迭代过程中从中移除元素。我们将在第20.6.1节讨论类Iterator。接口Collection的其他方法使程序能够确定集合的大小以及集合是否为空。

> **软件工程观察20.1**
> collection通常用作方法的参数类型，以允许对实现接口Collection的所有对象进行多态处理。

> **软件工程观察20.2**
> 大多数集合实现都提供一个接受Collection参数的构造函数，从而允许构造包含指定集合元素的新集合。

类**Collections**提供用于搜索、排序和对集合执行其他操作的静态方法。第20.7节详细介绍了类Collections中可用的方法。我们还介绍了该类的包装方法，这些方法允许你将集合视为**同步集合**（第20.13节）或**不可修改集合**（第20.14节）。当类的客户端需要查看集合的元素，但不应允许通过添加和删除元素来修改集合时，不可修改集合非常有用。同步集合用于多线程（在第26章讨论），它使程序能够并行执行操作。当程序的两个或多个线程共享一个集合时，可能会出现问题。打个比方，考虑一个交通路口。如果所有汽车都同时进入路口，可能会发生碰撞。出于这个原因，提供了交通灯来控制对路口的访问。同样，我们可以同步对集合的访问，以确保同一时间只有一个线程操作集合。类Collections的同步包装方法返回集合的同步版本，这些版本可以在程序的线程之间共享。

## 20.6 列表

列表（有时称为序列）是一个有序的Collection，可以包含重复元素。与数组索引类似，List索引从零开始（即，第一个元素的索引为零）。除了继承自Collection的方法外，List还提供通过索引操作元素、操作指定范围的元素、搜索元素以及获取ListIterator以访问元素的方法。

接口List由多个类实现，包括ArrayList、LinkedList和Vector。当你将基本类型值添加到这些类的对象时会发生自动装箱，因为它们仅存储对象的引用。类ArrayList和Vector是列表的可调整大小数组实现。在ArrayList或Vector的现有元素之间插入元素是一项低效操作——新元素之后的所有元素都必须移开，在包含大量元素的集合中，这可能是一项代价高昂的操作。LinkedList能够高效地在集合中间插入（或移除）元素。我们将在第22章讨论链表的架构。

ArrayList和Vector的行为几乎相同。Vector默认是同步的，而ArrayList不是。此外，类Vector源自Java 1.0，早于集合框架被添加到Java。因此，Vector有一些方法不属于接口List，且未在类ArrayList中实现，但执行相同的任务。例如，Vector方法addElement和add都将元素追加到Vector，但只有方法add在接口List中指定并由ArrayList实现。不同步的集合比同步集合提供更好的性能。出于这个原因，在不在线程间共享集合的程序中，通常更倾向于使用ArrayList而不是Vector。另外，Java集合API提供同步包装器（第20.13节），可用于向不同步的集合添加同步，并且Java并发API中提供了几个强大的同步集合。

**性能提示20.1**
ArrayList的行为类似于不同步的Vector，因此执行速度比Vector快，因为ArrayList没有线程同步的开销。

**软件工程观察20.3**
LinkedList可用于创建栈、队列和双端队列（deques，双端队列，发音为“decks”）。集合框架提供了这些数据结构中一些的实现。

以下三个小节演示了List和Collection的功能。第20.6.1节使用Iterator从ArrayList中移除元素。第20.6.2节使用ListIterator以及几个List-和LinkedList特定的方法。

### 20.6.1 ArrayList和Iterator

图20.2使用ArrayList（在第7.14节中介绍）来演示接口Collection的几个功能。该程序将两个Color数组放入ArrayList中，并使用Iterator从第一个ArrayList集合中移除第二个ArrayList集合中的元素。

```
// Fig. 20.2: CollectionTest.java
// Collection interface demonstrated via an ArrayList object.
import java.util.*;
import java.util.ArrayList;
import java.util.Collection;
import java.util.Iterator;

public class CollectionTest
{
   public static void main( String[] args )
   {
      // add elements in colors array to list
      String[] colors = { "MAGENTA", "RED", "WHITE", "BLUE", "CYAN" };
      List<String> list = new ArrayList<String>();

      for ( String color : colors )
         list.add( color ); // add color to end of list

      // add elements in removeColors array to removelist
      String[] removeColors = { "RED", "WHITE", "BLUE" };
```
