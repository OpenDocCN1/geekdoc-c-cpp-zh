

**软件工程观察 16.2**
StringBuilder 不是线程安全的。如果多个线程需要访问相同的动态字符串信息，请在代码中使用类 StringBuffer。类 StringBuilder 和 StringBuffer 提供相同的功能，但类 StringBuffer 是线程安全的。有关线程的更多详细信息，请参见第 26 章。

## 16.4.1 StringBuilder 构造函数

类 StringBuilder 提供四个构造函数。我们在图 16.10 中演示了其中三个。第 8 行使用无参数的 StringBuilder 构造函数来创建一个不包含任何字符且初始容量为 16 个字符（StringBuilder 的默认值）的 StringBuilder。第 9 行使用接受整数参数的 String 构造函数来创建一个不包含任何字符且初始容量由整数参数指定（即 10）的 StringBuilder。第 10 行使用接受 String 参数的 StringBuilder 构造函数来创建一个包含 String 参数中字符的 StringBuilder。初始容量是 String 参数中的字符数加 16。

第 12–14 行隐式使用类 StringBuilder 的 toString 方法，通过 printf 方法输出 StringBuilder。在第 16.4.4 节中，我们讨论 Java 如何使用 StringBuilder 对象来实现用于字符串连接的 + 和 += 运算符。

```java
// Fig. 16.10: StringBuilderConstructors.java
// StringBuilder constructors.
public class StringBuilderConstructors
{
   public static void main( String[] args )
   {
      StringBuilder buffer1 = new StringBuilder();
      StringBuilder buffer2 = new StringBuilder( 10 );
      StringBuilder buffer3 = new StringBuilder( "hello" );

      System.out.printf( "buffer1 = \"%s\"\\n", buffer1 );
      System.out.printf( "buffer2 = \"%s\"\\n", buffer2 );
      System.out.printf( "buffer3 = \"%s\"\\n", buffer3 );
   } // end main
} // end class StringBuilderConstructors
```

```
buffer1 = ""
buffer2 = ""
buffer3 = "hello"
```

Fig. 16.10 | StringBuilder 构造函数。

## 16.4.2 StringBuilder 方法 length、capacity、setLength 和 ensureCapacity

类 StringBuilder 提供方法 length 和 capacity，分别用于返回 StringBuilder 中当前的字符数以及在不分配更多内存的情况下可以存储在 StringBuilder 中的字符数。方法 ensureCapacity 保证 StringBuilder 至少具有指定的容量。方法 setLength 增加或减少 StringBuilder 的长度。图 16.11 演示了这些方法。

```java
// Fig. 16.11: StringBuilderCapLen.java
// StringBuilder length, setLength, capacity and ensureCapacity methods.

public class StringBuilderCapLen
{
   public static void main( String[] args )
   {
      StringBuilder buffer = new StringBuilder( "Hello, how are you?" );

      System.out.printf( "buffer = %s\nlength = %d\ncapacity = %d\n\n",
         buffer.toString(), buffer.length(), buffer.capacity() );

      buffer.ensureCapacity( 75 ); // line 13
      System.out.printf( "New capacity = %d\n\n", buffer.capacity() );

      buffer.setLength( 10 ); // line 17
      System.out.printf( "New length = %d\nbuffer = %s\n",
         buffer.length(), buffer.toString() );
   } // end main
} // end class StringBuilderCapLen
```

```
buffer = Hello, how are you?
length = 19
capacity = 35

New capacity = 75

New length = 10
buffer = Hello
```

Fig. 16.11 | StringBuilder length、setLength、capacity 和 ensureCapacity 方法。

该应用程序包含一个名为 buffer 的 StringBuilder。第 8 行使用接受 String 参数的 StringBuilder 构造函数，用 "Hello, how are you?" 初始化 StringBuilder。第 10–11 行打印 StringBuilder 的内容、长度和容量。请注意，在输出窗口中，StringBuilder 的容量最初为 35。请回顾，接受 String 参数的 StringBuilder 构造函数将容量初始化为作为参数传递的字符串长度加 16。

第 13 行使用方法 ensureCapacity 将 StringBuilder 的容量扩展到至少 75 个字符。实际上，如果原始容量小于参数，该方法将确保容量为指定参数和原始容量的两倍加 2 中的较大值。如果 StringBuilder 的当前容量超过指定容量，则其容量保持不变。

> **性能提示 16.4**
> 动态增加 StringBuilder 的容量可能需要相对较长的时间。执行大量此类操作会降低应用程序的性能。如果 StringBuilder 的大小将大幅增加（可能多次），则在开始时将其容量设置得较高将提高性能。

第 16 行使用方法 setLength 将 StringBuilder 的长度设置为 10。如果指定长度小于 StringBuilder 中当前的字符数，则缓冲区将被截断到指定长度（即，丢弃 StringBuilder 中指定长度之后的字符）。如果指定长度大于 StringBuilder 中当前的字符数，则会追加 null 字符（数值表示为 0 的字符），直到 StringBuilder 中的字符总数等于指定长度。

## 16.4.3 StringBuilder 方法 charAt、setCharAt、getChars 和 reverse

类 StringBuilder 提供方法 charAt、setCharAt、getChars 和 reverse 来操作 StringBuilder 中的字符（图 16.12）。方法 charAt（第 12 行）接受一个整数参数并返回 StringBuilder 中该索引处的字符。方法 getChars（第 15 行）将字符从 StringBuilder 复制到作为参数传递的字符数组中。该方法接受四个参数——在 StringBuilder 中应开始复制字符的起始索引、要从 StringBuilder 中复制的最后一个字符之后的一个索引、要将字符复制到的字符数组以及字符数组中应放置第一个字符的起始位置。方法 setCharAt（第 21 和 22 行）接受一个整数和一个字符参数，并将 StringBuilder 中指定位置的字符设置为该字符参数。方法 reverse（第 25 行）反转 StringBuilder 的内容。

> **常见编程错误 16.3**
> 尝试访问 StringBuilder 范围之外的字符（即，索引小于 0 或大于或等于 StringBuilder 长度）会导致 StringIndexOutOfBoundsException。

```java
// Fig. 16.12: StringBuilderChars.java
// StringBuilder methods charAt, setCharAt, getChars and reverse.

public class StringBuilderChars
{
   public static void main( String[] args )
   {
      StringBuilder buffer = new StringBuilder( "hello there" );

      System.out.printf( "buffer = %s\n", buffer.toString() );
      System.out.printf( "Character at 0: %s\nCharacter at 4: %s\n",
         buffer.charAt( 0 ), buffer.charAt( 4 ) );

      char[] charArray = new char[ buffer.length() ];
      buffer.getChars( 0, buffer.length(), charArray, 0 );
      System.out.print( "The characters are: " );

      for ( char character : charArray )
         System.out.print( character );

      buffer.setCharAt( 0, 'H' );
      buffer.setCharAt( 6, 'T' );
      System.out.printf( "\n%c\nbuffer = %s", buffer.toString() );
      buffer.reverse();
      System.out.printf( "\n\nbuffer = %s\n", buffer.toString() );
   } // end main
} // end class StringBuilderChars
```

```
buffer = hello there
Character at 0: h
Character at 4: o
The characters are: hello there
buffer = hello There
buffer = erehT olleH
```

Fig. 16.12 | StringBuilder 方法 charAt、setCharAt、getChars 和 reverse。（第 2 部分，共 2 部分）

## 16.4.4 StringBuilder append 方法

类 StringBuilder 提供重载的 append 方法（图 16.13），以允许将各种类型的值追加到 StringBuilder 的末尾。为每种原始类型以及字符数组、String、Object 等提供了版本。（请记住，方法 toString 生成任何对象的字符串表示。）每个方法接受其参数，将其转换为字符串并将其追加到 StringBuilder。

```java
// Fig. 16.13: StringBuilderAppend.java
// StringBuilder append methods.
public class StringBuilderAppend
{
   public static void main( String[] args )
   {
      Object objectRef = "hello";
      String string = "goodbye";
      char[] charArray = { 'a', 'b', 'c', 'd', 'e', 'f' };
      boolean booleanValue = true;
      char characterValue = 'Z';
      int integerValue = 7;
      long longValue = 10000000000L;
      float floatValue = 2.5f;
      double doubleValue = 33.333;

      StringBuilder lastBuffer = new StringBuilder( "last buffer" );
      StringBuilder buffer = new StringBuilder();

      buffer.append( objectRef );
```

Fig. 16.13 | StringBuilder append 方法。（第 1 部分，共 2 部分）

