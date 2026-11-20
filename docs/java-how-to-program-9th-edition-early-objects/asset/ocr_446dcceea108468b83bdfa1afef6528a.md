followed by a question mark (?), the quantifier becomes reluctant (sometimes called lazy). It then will match as few occurrences as possible as long as the match is still successful.

The zip code (line 40 in Fig. 16.20) matches a digit five times. This regular expression uses the digit character class and a quantifier with the digit 5 between braces. The phone number (line 46 in Fig. 16.20) matches three digits (the first one cannot be zero) followed by a dash followed by three more digits (again the first one cannot be zero) followed by four more digits.

String method matches checks whether an entire String conforms to a regular expression. For example, we want to accept “Smith” as a last name, but not “@Smith#”. If only a substring matches the regular expression, method matches returns false.

# Replacing Substrings and Splitting Strings

Sometimes it’s useful to replace parts of a string or to split a string into pieces. For this purpose, class String provides methods replaceAll, replaceFirst and split. These methods are demonstrated in Fig. 16.23.

```
// Fig. 16.23: RegexSubstitution.java
// String methods replaceFirst, replaceAll and split.
import java.util.Arrays.*;

public class RegexSubstitution
{
   public static void main( String[] args )
   {
      String firstString = "This sentence ends in 5 stars *****";
      String secondString = "1, 2, 3, 4, 5, 6, 7, 8";

      System.out.printf( "Original String 1: %s\n", firstString );

      // replace '*' with '^'
      firstString = firstString.replaceAll( "\\*", "^" );

      System.out.printf( "A substituted for *: %s\n", firstString );

      // replace 'stars' with 'carets'
      firstString = firstString.replaceAll( "stars", "carets" );

      System.out.printf(
         "\\carets\\" substituted for \\"stars\\": %s\n", firstString );

      // remove words with 'w'
      System.out.printf( "Every word replaced by \\"word\\": %s\n\n",
         firstString.replaceAll( "\\w+", "word" ) );

      System.out.printf( "Original String 2: %s\n", secondString );

      // replace first three digits with 'digit'
      for ( int i = 0; i < 3; i++ )
         secondString = secondString.replaceFirst( "\\d", "digit" );
      }
   }
}
```