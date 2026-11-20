

要从中复制字符的字符串。返回的子字符串包含从起始索引到字符串末尾的字符副本。指定超出字符串边界的索引会导致 StringIndexOutOfBoundsException。

第 15 行使用接受两个整数参数的 substring 方法——用于在原始字符串中复制字符的起始索引，以及要复制的最后一个字符之后的一个索引（即，复制直到但不包括字符串中的该索引）。返回的子字符串包含从原始字符串中指定字符的副本。指定超出字符串边界的索引会导致 StringIndexOutOfBoundsException。

### 16.3.6 连接字符串

字符串方法 concat（图 16.7）连接两个字符串对象，并返回一个包含两个原始字符串字符的新字符串对象。第 13 行的表达式 s1.concat( s2 ) 通过将 s2 中的字符追加到 s1 中的字符来形成一个字符串。s1 和 s2 引用的原始字符串不会被修改。

```
// Fig. 16.7: StringConcatenation.java
// String method concat.
public class StringConcatenation
{
   public static void main( String[] args )
   {
      String s1 = "Happy ";
      String s2 = "Birthday";

      System.out.printf( "s1 = %s\ns2 = %s\n", s1, s2 );
      System.out.printf( "Result of s1.concat( s2 ) = %s\n", s1.concat( s2 ) );
      System.out.printf( "s1 after concatenation = %s\n", s1 );
   } // end main
} // end class StringConcatenation
```

s1 = Happy
s2 = Birthday
Result of s1.concat( s2 ) = Happy Birthday
s1 after concatenation = Happy

图 16.7 | 字符串方法 concat。

### 16.3.7 各种字符串方法

类 String 提供多个方法，用于返回修改后的字符串副本或返回字符数组。这些方法在图 16.8 的应用程序中演示。

第 16 行使用字符串方法 replace 返回一个新字符串对象，其中 s1 中字符 'l'（小写 L）的每个出现都被字符 'L' 替换。方法 replace 保持原始字符串不变。如果字符串中没有第一个参数的出现，方法 replace 返回原始字符串。方法 replace 的重载版本使您可以替换子字符串而不是单个字符。

```
// Fig. 16.8: StringMiscellaneous.java
// String methods replace, toLowerCase, toUpperCase, trim and toCharArray.

public class StringMiscellaneous2
{
   public static void main( String[] args )
   {
      String s1 = "hello";
      String s2 = "GOODBYE";
      String s3 = "      spaces      ";

      System.out.printf( "s1 = %s\ns2 = %s\ns3 = %s\n\n", s1, s2, s3 );

      // test method replace
      System.out.printf(
         "Replace 'l' with 'L' in s1: %s\n%s\n\n", s1.replace( 'l', 'L' ),
         "Replace 'l' with 'L' in s1: %s\n%s\n\n", s1.replace( 'l', 'L' ) );

      // test toLowerCase and toUpperCase
      System.out.printf( "s1.toUpperCase() = %s\n", s1.toUpperCase() );
      System.out.printf( "s2.toLowerCase() = %s\n\n", s2.toLowerCase() );

      // test trim method
      System.out.printf( "s3 after trim = \"%s\"\n\n", s3.trim() );

      // test toCharArray method
      char[] charArray = s1.toCharArray();
      System.out.print( "s1 as a character array = " );

      for ( char character : charArray )
         System.out.print( character );

      System.out.println();
   } // end main
} // end class StringMiscellaneous2
```

```
s1 = hello
s2 = GOODBYE
s3 =       spaces
Replace 'l' with 'L' in s1: HeLLo
s1.toUpperCase() = HELLO
s2.toLowerCase() = goodbye
s3 after trim = "spaces"
s1 as a character array = hello
```

图 16.8 | 字符串方法 replace、toLowerCase、toUpperCase、trim 和 toCharArray。

第 19 行使用字符串方法 toUpperCase 生成一个新字符串，其中 s1 中存在相应小写字母的位置使用大写字母。该方法返回一个包含转换后字符串的新字符串对象，并保持原始字符串不变。如果没有字符可转换，方法 toUpperCase 返回原始字符串。

第 20 行使用字符串方法 toLowerCase 返回一个新字符串对象，其中 s2 中存在相应大写字母的位置使用小写字母。原始字符串保持不变。如果原始字符串中没有字符可转换，toLowerCase 返回原始字符串。

第 23 行使用字符串方法 trim 生成一个新字符串对象，用于删除 trim 作用的字符串开头和/或结尾处出现的所有空白字符。该方法返回一个包含不带前导或尾随空白的字符串的新字符串对象。原始字符串保持不变。如果开头和/或结尾处没有空白字符，trim 返回原始字符串。

第 26 行使用字符串方法 toCharArray 创建一个新字符数组，包含 s1 中字符的副本。第 29–30 行输出数组中的每个字符。

### 16.3.8 字符串方法 valueOf

如我们所见，Java 中的每个对象都有一个 toString 方法，使程序能够获取对象的字符串表示。不幸的是，此技术不能用于原始类型，因为它们没有方法。类 String 提供静态方法，接受任何类型的参数并将其转换为字符串对象。图 16.9 演示了 String 类的 valueOf 方法。

第 18 行的表达式 String.valueOf(charArray) 使用字符数组 charArray 创建一个新字符串对象。第 20 行的表达式 String.valueOf(charArray, 3, 3) 使用字符数组 charArray 的一部分创建一个新字符串对象。第二个参数指定使用字符的起始索引。第三个参数指定要使用的字符数。

```
// Fig. 16.9: StringValueOf.java
// String valueOf methods.

public class StringValueOf
{
   public static void main( String[] args )
   {
      char[] charArray = { 'a', 'b', 'c', 'd', 'e', 'f' };
      boolean booleanValue = true;
      char characterValue = 'Z';
      int integerValue = 7;
      long longValue = 10000000000L; // L suffix indicates long
      float floatValue = 2.5f; // f indicates that 2.5 is a float
      double doubleValue = 33.333; // no suffix, double is default
      Object objectRef = "hello"; // assign string to an Object reference

      System.out.printf(
         "char array = %s\n", String.valueOf( charArray ) );
      System.out.printf( "part of char array = %s\n",
         String.valueOf( charArray, 3, 3 ) );
      System.out.printf( "%s\n",
         String.valueOf( booleanValue ) );
      System.out.printf( "%s\n", String.valueOf( characterValue ) );
      System.out.printf( "int = %s\n", String.valueOf( integerValue ) );
      System.out.printf( "long = %s\n", String.valueOf( longValue ) );
      System.out.printf( "float = %s\n", String.valueOf( floatValue ) );
      System.out.printf(
      "double = %s\n", String.valueOf( doubleValue ) );
      System.out.printf( "object = %s", String.valueOf( objectRef ) );
   } // end main
} // end class StringValueOf
```

```
char array = abcdef
part of char array = def
boolean = true
char = Z
int = 7
long = 10000000000
float = 2.5
double = 33.333
Object = hello
```

图 16.9 | 字符串 valueOf 方法：（第 2 部分，共 2 部分）。

方法 valueOf 有其他七个版本，分别接受 boolean、char、int、long、float、double 和 Object 类型的参数。这些在第 21–30 行中演示。接受 Object 作为参数的 valueOf 版本可以这样做，因为所有对象都可以使用方法 toString 转换为字符串。

>[注意：第 12–13 行分别使用文字值 10000000000 和 2.5f 作为 long 变量 longValue 和 float 变量 floatValue 的初始值。默认情况下，Java 将整数文字视为 int 类型，将浮点数文字视为 double 类型。在文字 10000000000 后附加字母 L 并在文字 2.5 后附加字母 f 向编译器指示 10000000000 应被视为 long，2.5 应被视为 float。可以使用大写 L 或小写 l 表示 long 类型的变量，可以使用大写 F 或小写 f 表示 float 类型的变量。]

## 16.4 类 StringBuilder

我们现在讨论类 StringBuilder 的特性，用于创建和操作动态字符串信息——即可修改的字符串。每个 StringBuilder 都能够存储由其容量指定的字符数。如果 StringBuilder 的容量被超过，容量将扩展以容纳额外的字符。

> **性能提示 16.2**
> Java 可以对涉及 String 对象的某些操作进行优化（例如，从多个变量引用同一个 String 对象），因为它知道这些对象不会更改。如果数据不会更改，应使用 String（而不是 StringBuilder）。

> **性能提示 16.3**
> 在经常执行字符串连接或其他字符串修改的程序中，使用类 StringBuilder 实现修改通常更高效。

