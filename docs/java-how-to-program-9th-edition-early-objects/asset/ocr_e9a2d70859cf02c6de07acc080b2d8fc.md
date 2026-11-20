tems. Common number systems include decimal (base 10), octal (base 8), hexadecimal (base 16) and binary (base 2). The base of a number is also known as its radix. For more information on conversions between number systems, see Appendix H.

Line 28 uses method forDigit to convert the integer digit to a character in the number system specified by the integer radix (the base of the number). For example, the decimal integer 13 in base 16 (the radix) has the character value ‘d’. Lowercase and uppercase letters represent the same value in number systems. Line 35 uses method digit to convert variable character into an integer in the number system specified by the integer radix (the base of the number). For example, the character ‘A’ is the base 16 (the radix) representation of the base 10 value 10. The radix must be between 2 and 36, inclusive.

```
```java
// Fig. 16.16: StaticCharMethods2.java
// Character class static conversion methods.
import java.util.Scanner;

public class StaticCharMethods2
{
   // executes application
   public static void main( String[] args )
   {
      Scanner scanner = new Scanner( System.in );

      // get radix
      System.out.print( "Please enter a radix:" );
      int radix = scanner.nextInt();

      // get user choice
      System.out.printf(
         "Please choose one:\\n1 -- %s\\n2 -- %s\\n",
         "Convert digit to character", "Convert character to digit" );
      int choice = scanner.nextInt();

      // process request
      switch ( choice )
      {
         case 1: // convert digit to character
            System.out.print( "Enter a digit:" );
            int digit = scanner.nextInt();
            System.out.printf( "Convert digit to character: %s\\n",
               Character.forDigit( digit, radix ) );
            break;

         case 2: // convert character to digit
            System.out.print( "Enter a character:" );
            char character = scanner.next().charAt( 0 );
            System.out.printf( "Convert character to digit: %s\\n",
               Character.digit( character, radix ) );
            break;
         } // end switch
      } // end main
   } // end class StaticCharMethods2
```
```

Fig. 16.16 | Character class static conversion methods. (Part 1 of 2).