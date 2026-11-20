

22 buffer.append( "\n" );
23 buffer.append( string );
24 buffer.append( "\n" );
25 buffer.append( charArray );
26 buffer.append( "\n" );
27 buffer.append( charArray, 0, 3 );
28 buffer.append( "\n" );
29 buffer.append( booleanValue );
30 buffer.append( "\n" );
31 buffer.append( characterValue );
32 buffer.append( "\n" );
33 buffer.append( integerValue );
34 buffer.append( "\n" );
35 buffer.append( longValue );
36 buffer.append( "\n" );
37 buffer.append( floatValue );
38 buffer.append( "\n" );
39 buffer.append( doubleValue );
40 buffer.append( "\n" );
41 buffer.append( lastBuffer );
42
43 System.out.printf( "buffer contains %s\n", buffer.toString() );
44 } // end main
45 } // end StringBuilderAppend

```
buffer contains hello
goodbye
abcdef
abc
true
Z
7
10000000000
2.5
33.333
last buffer
```

### 图 16.13 | StringBuilder 追加方法：(第 2 部分，共 2 部分).

实际上，编译器可以使用 StringBuilder（或 StringBuffer）和 append 方法来实现 + 和 += 字符串连接运算符。例如，假设有如下声明

```
String string1 = "hello";
String string2 = "BC";
int value = 22;
```

语句

```
String s = string1 + string2 + value;
```

连接 "hello"、"BC" 和 22。连接操作可以按如下方式执行：

```
String s = new StringBuilder().append( "hello" ).append( "BC" ).append( 22 ).toString();
```

首先，前面的语句创建一个空的 StringBuilder，然后向其中追加字符串 "hello" 和 "BC" 以及整数 22。接着，StringBuilder 的 toString 方法将 StringBuilder 转换为 String 对象以赋值给 String s。语句

```
s = new StringBuilder().append( s ).append( "!" ).toString();
```

这会创建一个空的 StringBuilder，然后向其中追加 s 的当前内容及 "!"。接着，StringBuilder 的 toString 方法（此处必须显式调用）将 StringBuilder 的内容作为 String 返回，并将结果赋值给 s。

## 16.4.5 StringBuilder 插入和删除方法

StringBuilder 提供了重载的 insert 方法，用于在 StringBuilder 的任何位置插入各种类型的值。提供了针对基本类型以及字符数组、String、Object 和 CharSequence 的版本。每个方法都接受第二个参数，并将其插入到第一个参数指定的索引处。如果第一个参数小于 0 或大于 StringBuilder 的长度，则会发生 StringIndexOutOfBoundsException。StringBuilder 类还提供 delete 和 deleteCharAt 方法，用于删除 StringBuilder 中任何位置的字符。delete 方法接受两个参数——起始索引以及要删除的字符结束位置之后的一个索引。从起始索引开始直到但不包括结束索引的所有字符都会被删除。deleteCharAt 方法接受一个参数——要删除的字符的索引。无效索引会导致这两个方法抛出 StringIndexOutOfBoundsException。图 16.14 演示了 insert、delete 和 deleteCharAt 方法。

```java
// Fig. 16.14: StringBuilderInsertDelete.java
// StringBuilder methods insert, delete and deleteCharAt.

public class StringBuilderInsertDelete
{
   public static void main( String[] args )
   {
      Object ref = "hello";
      String string = "goodbye";
      char[] charArray = { 'a', 'b', 'c', 'd', 'e', 'f' };
      boolean booleanValue = true;
      int integerValue = 7;
      long longValue = 10000000;
      float floatValue = 2.5f; // f suffix indicates that 2.5 is a float
      double doubleValue = 33.333;

      StringBuilder buffer = new StringBuilder();

      buffer.insert( 0, ref );
      buffer.insert( 0, " " ); // each of these contains two spaces
      buffer.insert( 0, string );
      buffer.insert( 0, "" );
      buffer.insert( 0, charArray );
      buffer.insert( 0, "" );
      buffer.insert( 0, charArray, 3, 3 );
      buffer.insert( 0, "" );
      buffer.insert( 0, booleanValue );
      buffer.insert( 0, charValue );
      buffer.insert( 0, charArrayValue );
      buffer.insert( 0, "" );
      buffer.insert( 0, integerValue );
      buffer.insert( 0, "" );
      buffer.insert( 0, longValue );
      buffer.insert( 0, "" );
      buffer.insert( 0, floatValue );
      buffer.insert( 0, "" );
      buffer.insert( 0, doubleValue );
      System.out.printf(
         "buffer after inserts:%s%n%s%n", buffer.toString() );
      buffer.deleteCharAt( 10 ); // delete 5 in 2.5
      buffer.delete( 2, 6 ); // delete 333 in 33.333
      System.out.printf(
         "buffer after deletes:%s%n%s%n", buffer.toString() );
   } // end main
} // end class StringBuilderInsertDelete
```

```
buffer after inserts:
33.333 2.5 10000000 7 K true def abcdef goodbye hello
buffer after deletes:
33 2. 10000000 7 K true def abcdef goodbye hello
```

### 图 16.14 | StringBuilder 的 insert、delete 和 deleteCharAt 方法。(第 2 部分，共 2 部分.)

## 16.5 Character 类

Java 提供了八种包装类——Boolean、Character、Double、Float、Byte、Short、Integer 和 Long——使基本类型值可以被当作对象处理。在本节中，我们介绍 Character 类——即基本类型 char 的包装类。

Character 的大多数方法都是静态方法，旨在方便处理单个 char 值。这些方法至少接受一个字符参数，并对字符执行测试或操作。Character 类还包含一个接受 char 参数的构造函数，用于初始化 Character 对象。Character 类的大多数方法将在接下来的三个示例中介绍。有关 Character 类（以及所有包装类）的更多信息，请参阅 Java API 文档中的 java.lang 包。

图 16.15 演示了用于测试字符以确定其是否为特定字符类型的静态方法，以及用于对字符执行大小写转换的静态方法。您可以输入任何字符并将这些方法应用于该字符。

第 15 行使用 Character 方法 isDefined 来确定字符 c 是否在 Unicode 字符集中定义。如果是，该方法返回 true；否则，返回 false。第 16 行使用 Character 方法 isDigit 来确定字符 c 是否为定义的 Unicode 数字。如果是，该方法返回 true；否则，返回 false。

```java
// Fig. 16.15: StaticCharMethods.java
// Character static methods for testing characters and converting case.
import java.util.Scanner;

public class StaticCharMethods
{
   public static void main( String[] args )
   {
      Scanner scanner = new Scanner( System.in ); // create scanner
      System.out.print( "Enter a character and press Enter" );
      String input = scanner.next();

      char c = input.charAt( 0 ); // get input character

      // display character info
      System.out.printf( "%s defined: %b%n", "Character.isDefined( c )",
         Character.isDefined( c ) );
      System.out.printf( "%s digit: %b%n", "Character.isDigit( c )",
         Character.isDigit( c ) );
      System.out.printf( "%s first character in a Java identifier: %b%n",
         "Character.isJavaIdentifierStart( c )",
         Character.isJavaIdentifierStart( c ) );
      System.out.printf( "%s part of a Java identifier: %b%n",
         "Character.isJavaIdentifierPart( c )",
         Character.isJavaIdentifierPart( c ) );
      System.out.printf( "%s letter: %b%n", "Character.isLetter( c )",
         Character.isLetter( c ) );
      System.out.printf(
         "%s letter or digit: %b%n", "Character.isLetterOrDigit( c )",
         Character.isLetterOrDigit( c ) );
      System.out.printf( "%s lowercase: %b%n", "Character.isLowerCase( c )",
         Character.isLowerCase( c ) );
      System.out.printf( "%s uppercase: %b%n", "Character.isUpperCase( c )",
         Character.isUpperCase( c ) );
      System.out.printf( "%s to uppercase: %s%n",
         "Character.toUpperCase( c )",
         Character.toUpperCase( c ) );
      System.out.printf( "%s to lowercase: %s%n",
         "Character.toLowerCase( c )",
         Character.toLowerCase( c ) );
   } // end main
} // end class StaticCharMethods
```

Enter a character and press Enter
A
is defined: true
is digit: false
is first character in a Java identifier: true
is part of a Java identifier: true
is letter: true
is letter or digit: true
is lowercase: false
is uppercase: true
to upper case: A
to lower case: a

