

紧跟在“+”之后的子表达式的更多出现。因此，“A*”和“A+”都会匹配“AAA”或“A”，但只有“A*”会匹配空字符串。

如果方法 validateFirstName 返回 true（图 16.21 的第 29 行），应用程序将尝试通过调用 validateLastName（图 16.20 的第 13–16 行）来验证姓氏（第 31 行）。用于验证姓氏的正则表达式匹配由空格、撇号或连字符分隔的任意数量的字母。

图 16.21 的第 33 行调用方法 validateAddress（图 16.20 的第 19–23 行）来验证地址。第一个字符类匹配一个或多个数字（\d+）。使用两个 \ 字符，因为 \ 通常在字符串中启动转义序列。因此，String 中的 \d 表示正则表达式模式 \d。然后我们匹配一个或多个空白字符（\s+）。字符“|”匹配其左侧或右侧的表达式。例如，“Hi (John|Jane)”同时匹配“Hi John”和“Hi Jane”。括号用于对正则表达式的部分进行分组。在此示例中，| 的左侧匹配单个单词，右侧匹配由任意数量空格分隔的两个单词。因此，地址必须包含一个数字，后跟一个或两个单词。因此，“10 Broadway”和“10 Main Street”在此示例中都是有效地址。城市（图 16.20 的第 26–29 行）和州（图 16.20 的第 32–35 行）方法也匹配至少一个字符的任意单词，或者，如果单词由单个空格分隔，则匹配至少一个字符的任意两个单词，因此 Walt 和 West Newton 都会匹配。

## 限定符

星号（*）和加号（+）正式称为限定符。图 16.22 列出了所有限定符。我们已经讨论了星号（*）和加号（+）限定符的工作原理。所有限定符仅影响紧跟在限定符之前的子表达式。限定符问号（?）匹配其量化的表达式的零次或一次出现。包含一个数字的一组大括号（{n}）匹配其量化的表达式的恰好 n 次出现。我们在图 16.20 或第 40 行中演示了此限定符以验证邮政编码。在大括号内的数字后加上逗号，匹配量化表达式的至少 n 次出现。包含两个数字的一组大括号（{n,m}）匹配其限定的表达式的 n 到 m 次出现。限定符可以应用于括号内的模式以创建更复杂的正则表达式。

| 限定符 | 匹配 |
| :--- | :--- |
| * | 匹配模式的零次或多次出现。 |
| + | 匹配模式的一次或多次出现。 |
| ? | 匹配模式的零次或一次出现。 |
| {n} | 匹配恰好 n 次出现。 |
| {n,} | 匹配至少 n 次出现。 |
| {n, m} | 匹配 n 到 m 次（包含 n 和 m）出现。 |

图 16.22 | 正则表达式中使用的限定符。

所有限定符都是贪婪的。这意味着只要匹配仍然成功，它们就会尽可能多地匹配出现次数。但是，如果这些限定符后面跟着一个问号（?），则限定符变为非贪婪的（有时称为懒惰的）。然后它将在匹配仍然成功的情况下尽可能少地匹配出现次数。

邮政编码（图 16.20 中的第 40 行）匹配五次数字。此正则表达式使用数字字符类和带有大括号内数字 5 的限定符。电话号码（图 16.20 中的第 46 行）匹配三个数字（第一个不能为零），后跟一个连字符，再跟三个数字（同样第一个不能为零），再跟四个数字。

String 方法 matches 检查整个字符串是否符合正则表达式。例如，我们希望接受“Smith”作为姓氏，但不接受“@Smith#”。如果只有子字符串匹配正则表达式，则方法 matches 返回 false。

## 替换子字符串和拆分字符串

有时替换字符串的一部分或将字符串拆分成片段很有用。为此，类 String 提供了方法 replaceAll、replaceFirst 和 split。图 16.23 演示了这些方法。

```java
// Fig. 16.23: RegexSubstitution.java
// String methods replaceFirst, replaceAll and split.
import java.util.Arrays;

public class RegexSubstitution
{
   public static void main( String[] args )
   {
      String firstString = "This sentence ends in 5 stars *****";
      String secondString = "1, 2, 3, 4, 5, 6, 7, 8";

      System.out.printf( "Original String 1: %s\n", firstString );

      // replace '*' with '^'
      firstString = firstString.replaceAll( "\\*", "^" );

      System.out.printf( "^ substituted for *: %s\n", firstString );

      // replace 'stars' with 'carets'
      firstString = firstString.replaceAll( "stars", "carets" );

      System.out.printf(
         "\"carets\" substituted for \"stars\": %s\n", firstString );

      // remove words with 'w'
      System.out.printf( "Every word replaced by \"word\": %s\n\n",
         firstString.replaceAll( "\\w+", "word" ) );

      System.out.printf( "Original String 2: %s\n", secondString );

      // replace first three digits with 'digit'
      for ( int i = 0; i < 3; i++ )
         secondString = secondString.replaceFirst( "\\d", "digit" );

      System.out.printf(
         "First 3 digits replaced by \"digit\": %s%n", secondString );

      System.out.print( "String split at commas: " );
      String[] results = secondString.split( "\\s*,\\s*" ); // split on commas
      System.out.println( Arrays.toString( results ) );
   } // end main
} // end class RegexSubstitution
```

原始字符串 1: This sentence ends in 5 stars *****
^ 替换为 *: This sentence ends in 5 stars ^^^^^
"carets" 替换为 "stars": This sentence ends in 5 carets ^^^^^
每个单词替换为 "word": word word word word word ^^^^^

原始字符串 2: 1, 2, 3, 4, 5, 6, 7, 8
前 3 个数字替换为 "digit" : digit, digit, digit, 4, 5, 6, 7, 8
在逗号处拆分字符串: ["digit", "digit", "digit", "4", "5", "6", "7", "8"]

图 16.23 | String 方法 replaceFirst、replaceAll 和 split。（第 2 部分，共 2 部分）。

方法 replaceAll 在原始字符串匹配正则表达式（第一个参数）的任何位置，用新文本（第二个参数）替换字符串中的文本。第 15 行将 firstString 中的每个 "*" 实例替换为 "^"。正则表达式 ("\\*") 在字符 * 前面加上两个反斜杠。通常，* 是一个限定符，表示正则表达式应匹配前面模式的任意数量出现。但是，在第 15 行，我们想要查找字面字符 * 的所有出现——为此，我们必须用字符 \ 转义字符 *。用 \ 转义特殊正则表达式字符指示匹配引擎查找实际字符。由于表达式存储在 Java String 中，而 \ 是 Java String 中的特殊字符，因此必须包含额外的 \。因此，Java String "\\*" 表示正则表达式模式 \*，它匹配搜索字符串中的单个 * 字符。在第 20 行，firstString 中正则表达式 "stars" 的每个匹配项都被替换为 "carets"。第 27 行使用 replaceAll 将字符串中的所有单词替换为 "word"。

方法 replaceFirst（第 33 行）替换模式匹配的第一个出现。Java 字符串是不可变的；因此，方法 replaceFirst 返回一个新字符串，其中相应的字符已被替换。此行获取原始字符串，并用 replaceFirst 返回的字符串替换它。通过迭代三次，我们将 secondString 中数字（\d）的前三个实例替换为文本 "digit"。

方法 split 将字符串分割成多个子字符串。文本在任何匹配指定正则表达式的位置都会被拆分。方法 split 返回一个字符串数组，包含正则表达式匹配项之间的子字符串。在第 39 行，我们使用方法 split 对逗号分隔的整数字符串进行分词。参数是定位分隔符的正则表达式。在此示例中，我们使用正则表达式 "\\s*,\\s*" 在出现逗号的任何位置分隔子字符串。通过匹配任何空白字符，我们消除了生成子字符串中的多余空格。逗号和空白字符不会作为子字符串的一部分返回。同样，Java 字符串 "\\s*,\\s*" 表示正则表达式 ,\s*。第 40 行使用 Arrays.toString 以方括号和逗号分隔的形式显示数组 results 的内容。

