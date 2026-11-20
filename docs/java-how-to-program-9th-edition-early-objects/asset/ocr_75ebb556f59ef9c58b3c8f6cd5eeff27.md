cause each character has a single definition (i.e., a is always U+0061, % is always U+0025). This enables corporations to manage the high demands of international markets by processing different writing systems at the same time. All characters can be managed in an identical manner, thus avoiding any confusion caused by different character-code architectures. Moreover, managing data in a consistent manner eliminates data corruption, because data can be sorted, searched and manipulated using a consistent process.

Another advantage of the Unicode Standard is portability (i.e., software that can execute on disparate computers or with disparate operating systems). Most operating systems, databases, programming languages (including Java and Microsoft’s .NET languages) and web browsers currently support, or are planning to support, Unicode.

A disadvantage of the Unicode Standard is the amount of memory required by UTF-16 and UTF-32. ASCII character sets are 8-bits in length, so they require less storage than the default 16-bit Unicode character set. The double-byte character set (DBCS) encodes Asian characters with one or two bytes per character. The multibyte character set (MBCS) encodes characters with a variable number of bytes per character. In such instances, the UTF-16 or UTF-32 encoding forms may be used with little hindrance on memory and performance.

Another disadvantage of Unicode is that although it includes more characters than any other character set in common use, it does not yet encode all of the world’s written characters. Also, UTF-8 and UTF-16 are variable-width encoding forms, so characters occupy different amounts of memory.

# L.5 Using Unicode

Numerous programming languages (e.g., C, Java, JavaScript, Perl, Visual Basic) provide some level of support for the Unicode Standard. The application shown in Fig. L.3–Fig. L.4 prints the text “Welcome to Unicode!” in eight different languages: English, Russian, French, German, Japanese, Portuguese, Spanish and Traditional Chinese.

```
```java
// Fig. L.3: UnicodeFrame.java
// Demonstrating how to use Unicode in Java programs.
import java.awt.GridLayout;
import javax.swing.JFrame;
import java.swing.JLabel;
public class UnicodeFrame extends JFrame
{
   // constructor creates JLabels to display Unicode
   public UnicodeFrame()
   {
      super( "Demonstrating Unicode" );
      setLayout( new GridLayout( 8, 1 ) ); // set frame layout
      // create JLabels using Unicode
      JLabel englishLabel = new JLabel( "\u0057\u0065\u006c\u0063\u006f\u006d\u0065" +
         "\u006f\u006e\u0064\u006f\u006e\u0065\u006c\u0069\u006e\u0067\u0075\u006e\u0069\u0063\u006f\u0064\u0065" );
```
```

Fig. L.3 | Java application that uses Unicode encoding (Part 1 of 2).