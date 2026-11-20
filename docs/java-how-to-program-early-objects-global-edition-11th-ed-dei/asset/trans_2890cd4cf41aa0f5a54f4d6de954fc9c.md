
**性能提示 14.4**
Java 可以对 String 对象执行某些优化（例如，从多个变量引用同一个 String 对象），因为它知道这些对象不会更改。如果数据不会更改，应使用 String 对象（而不是 StringBuilder 变量）。

**性能提示 14.5**
在频繁执行字符串连接或其他字符串修改的程序中，使用类 StringBuilder 实现修改通常更高效。

**软件工程观察 14.1**
StringBuilder 不是线程安全的。如果多个线程需要访问相同的动态字符串信息，请在代码中使用类 StringBuilder。类 StringBuilder 和 StringBuffer 提供相同的功能，但类 StringBuffer 是线程安全的。有关线程的更多详细信息，请参见第 23 章。

## 14.4.1 StringBuilder 构造函数

类 StringBuilder 提供四个构造函数。我们在图 14.10 中演示了其中三个。第 6 行使用无参数的 StringBuilder 构造函数来创建一个不包含任何字符且初始容量为 16 个字符（StringBuilder 的默认值）的 StringBuilder。第 7 行使用接受整数参数的 StringBuilder 构造函数来创建一个不包含任何字符且初始容量由整数参数指定（即 10）的 StringBuilder。第 8 行使用接受 String 参数的 StringBuilder 构造函数来创建一个包含 String 参数中字符的 StringBuilder。初始容量是 String 参数中的字符数加 16。第 10–12 行隐式使用类 StringBuilder 的 toString 方法，通过 printf 方法输出字符串。在第 14.4.4 节中，我们将讨论 Java 如何使用 StringBuilder 对象来实现字符串连接的 + 和 += 运算符。

```java
// Fig. 14.10: StringBuilderConstructors.java
// StringBuilder constructors.
public class StringBuilderConstructors {
   public static void main(String[] args) {
      StringBuilder buffer1 = new StringBuilder();
      StringBuilder buffer2 = new StringBuilder(10);
      StringBuilder buffer3 = new StringBuilder("hello");

      System.out.printf("buffer1 = \"%s\"\n", buffer1);
      System.out.printf("buffer2 = \"%s\"\n", buffer2);
      System.out.printf("buffer3 = \"%s\"\n", buffer3);
   }
}
```

```
buffer1 = ""
buffer2 = ""
buffer3 = "hello"
```

图 14.10 | StringBuilder 构造函数。

## 14.4.2 StringBuilder 方法 length、capacity、setLength 和 ensureCapacity

类 StringBuilder 的 length 和 capacity 方法分别返回 StringBuilder 中当前的字符数以及在不分配更多内存的情况下可以存储的字符数。方法 ensureCapacity 保证 StringBuilder 至少具有指定的容量。方法 setLength 增加或减少 StringBuilder 的长度。图 14.11 演示了这些方法。

```java
// Fig. 14.11: StringBuilderCapLen.java
// StringBuilder length, setLength, capacity and ensureCapacity methods.
public class StringBuilderCapLen {
 public static void main(String[] args) {
 StringBuilder buffer = new StringBuilder("Hello, how are you?");
 System.out.printf("buffer = %s\nlength = %d\ncapacity = %d\n\n",
 buffer.toString(), buffer.length(), buffer.capacity());
 buffer.ensureCapacity(75);
 System.out.printf("New capacity = %d\n\n", buffer.capacity());
 buffer.setLength(10);
 System.out.printf("New length = %d\nbuffer = %s\n",
 buffer.length(), buffer.toString());
 }
}
```

![](img/4280821619cd5e3c795c4b5e26f298e0_633_0.png)

图 14.11 | StringBuilder length、setLength、capacity 和 ensureCapacity 方法。

该应用程序包含一个名为 buffer 的 StringBuilder。第 6 行使用接受 String 参数的 StringBuilder 构造函数，用 "Hello, how are you?" 初始化 StringBuilder。第 8–9 行打印 StringBuilder 的内容、长度和容量。请注意，在输出窗口中，StringBuilder 的初始容量为 35。请回顾，接受 String 参数的 StringBuilder 构造函数将容量初始化为作为参数传递的字符串长度加 16。

第 11 行使用方法 ensureCapacity 将 StringBuilder 的容量扩展到至少 75 个字符。实际上，如果原始容量小于参数，该方法将确保容量为指定参数与原始容量的两倍加 2 中的较大值。如果 StringBuilder 的当前容量超过指定容量，则其容量保持不变。

**性能提示 14.6**
动态增加 StringBuilder 的容量可能需要相对较长的时间。执行大量此类操作会降低应用程序的性能。如果 StringBuilder 的大小将大幅增加（可能多次），则在开始时将其容量设置得较高将提高性能。

第 14 行使用方法 setLength 将 StringBuilder 的长度设置为 10。如果指定长度小于 StringBuilder 中当前的字符数，则其内容将被截断到指定长度（即，丢弃 StringBuilder 中指定长度之后的字符）。如果指定长度大于 StringBuilder 中当前的字符数，则会追加 null 字符（数值表示为 0 的字符），直到 StringBuilder 中的字符总数等于指定长度。

## 14.4.3 StringBuilder 方法 charAt、setCharAt、getChars 和 reverse

类 StringBuilder 提供 charAt、setCharAt、getChars 和 reverse 方法来操作 StringBuilder 中的字符（图 14.12）。方法 charAt（第 10 行）接受一个整数参数并返回 StringBuilder 中该索引处的字符。方法 getChars（第 13 行）将字符从 StringBuilder 复制到作为参数传递的字符数组中。该方法接受四个参数——StringBuilder 中应开始复制字符的起始索引、StringBuilder 中要复制的最后一个字符之后的一个索引、要将字符复制到的字符数组以及字符数组中应放置第一个字符的起始位置。方法 setCharAt（第 20 和 21 行）接受一个整数和一个字符参数，并将 StringBuilder 中指定位置的字符设置为该字符参数。方法 reverse（第 24 行）反转 StringBuilder 的内容。尝试访问 StringBuilder 范围之外的字符会导致 StringIndexOutOfBoundsException。

```java
// Fig. 14.12: StringBuilderChars.java
// StringBuilder methods charAt, setCharAt, getChars and reverse.
public class StringBuilderChars {
   public static void main(String[] args) {
      StringBuilder buffer = new StringBuilder("hello there");
      System.out.printf("buffer = %s\n", buffer.toString());
      System.out.printf("Character at 0: %s\nCharacter at 4: %s\n",
         buffer.charAt(0), buffer.charAt(4));
      char[] charArray = new char[buffer.length()];
      buffer.getChars(0, buffer.length(), charArray, 0);
      System.out.print("The characters are: ");
   }
}
```

图 14.12 | StringBuilder 方法 charAt、setCharAt、getChars 和 reverse。（第 1 部分，共 2 部分）。

```java
16	for (char character : charArray) {
17		System.out.print(character);
18	}
19
20	buffer.setCharAt(0, 'H');
21	buffer.setCharAt(6, 'T');
22	System.out.printf("%s%nbuffer = %s", buffer.toString());
23
24	buffer.reverse();
25	System.out.printf("%s%nbuffer = %s%n", buffer.toString());
26	}
27	}
```

```
buffer = hello there
Character at 0: h
Character at 4: o
The characters are: hello there
buffer = Hello There
buffer = erehT olleH
```

图 14.12 | StringBuilder 方法 charAt、setCharAt、getChars 和 reverse。（第 2 部分，共 2 部分。）

## 14.4.4 StringBuilder append 方法

类 StringBuilder 提供重载的 append 方法（图 14.13），以允许将各种类型的值追加到 StringBuilder 的末尾。为每种原始类型以及字符数组、Strings、Objects 等提供了版本。（请记住，方法 toString 会生成任何 Object 的字符串表示。）每个方法接受其参数，将其转换为字符串并将其追加到 StringBuilder。调用 System.getProperty("line.separator") 返回与平台无关的换行符。

```java
1	// Fig. 14.13: StringBuilderAppend.java
2	// StringBuilder append methods.
3
4	public class StringBuilderAppend
5	{
6	   public static void main(String[] args)
7	   {
8	      Object objectRef = "hello";
9	      String string = "goodbye";
10	     char[] charArray = { 'a', 'b', 'c', 'd', 'e', 'f' };
11	     boolean booleanValue = true;
12	     char characterValue = 'Z';
13	     int integerValue = 7;
14	     long longValue = 10000000000L;
15	     float floatValue = 2.5f;
16	     double doubleValue = 33.333;
```

图 14.13 | StringBuilder append 方法。（第 1 部分，共 2 部分。）

