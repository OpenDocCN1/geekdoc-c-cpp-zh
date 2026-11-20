
1.234568E+07
12345678.900000
1.23457e+07
1.23457E+07

Fig. G.4 | Using floating-point conversion characters. (Part 2 of 2)

## 6.6 Printing Strings and Characters

The c and s conversion characters print individual characters and strings, respectively. Conversion characters c and C require a char argument. Conversion characters s and S can take a String or any object as an argument. When conversion characters c and S are used, the output is displayed in uppercase letters. Figure G.5 displays characters, strings and objects with conversion characters c and s. Autoboxing occurs at line 9 when an int constant is assigned to an Integer object. Line 15 outputs an Integer argument with the conversion character s, which implicitly invokes the toString method to get the integer value. You can also output an Integer object using the %f format specifier. In this case, the int value in the Integer object will be unboxed and output.

> **Common Programming Error G.1**
> Using %c to print a String causes an IllegalFormatConversionException—a String cannot be converted to a character.

```java
// Fig. G.5: CharStringConversion.java
// Using character and string conversion characters.
public class CharStringConversion
{
   public static void main( String[] args )
   {
      char character = 'A'; // initialize char
      String string = "This is also a string"; // String object
      Integer integer = 1234; // initialize integer (autoboxing)

      System.out.printf( "%c%n", character );
      System.out.printf( "%s%n", "This is a string" );
      System.out.printf( "%S%n", string );
      System.out.printf( "%S%n", string );
      System.out.printf( "%s%n", integer ); // implicit call to toString
   } // end main
} // end class CharStringConversion
```

```
A
This is a string
THIS is also a string
1234
```

Fig. G.5 | Using character and string conversion characters.

## G.7 Printing Dates and Times

The conversion character t (or T) is used to print dates and times in various formats. It’s always followed by a conversion suffix character that specifies the date and/or time format. When conversion character T is used, the output is displayed in uppercase letters. Figure G.6 lists the common conversion suffix characters for formatting date and time compositions that display both the date and the time. Figure G.7 lists the common conversion suffix characters for formatting dates. Figure G.8 lists the common conversion suffix characters for formatting times. For the complete list of conversion suffix characters, visit java.sun.com/javase/6/docs/api/java/util/Formatter.html.

| Conversion suffix character | Description |
|---|---|
| c | Display date and time formatted as day month date hour:minute:second time-zone year with three characters for day and month, two digits for date, hour, minute and second and four digits for year—For example, Mar 03 16:30:25 GMT-05:00 2004. The 24-hour clock is used. GMT-05:00 is the time zone. |
| F | Display date formatted as year-month-date with four digits for the year and two digits each for the month and date (e.g., 2004-05-04). |
| D | Display date formatted as month/day/year with two digits each for the month, day and year (e.g., 03/03/04). |
| r | Display time in 12-hour format as hour:minute:second AM/PM with two digits each for the hour, minute and second (e.g., 04:30:25 PM). |
| R | Display time formatted as hour:minute with two digits each for the hour and minute (e.g., 16:30). The 24-hour clock is used. |
| T | Display time as hour:minute:second with two digits for the hour, minute and second (e.g., 16:30:25). The 24-hour clock is used. |

**Fig. G.6** | Date and time composition conversion suffix characters.

| Conversion suffix character | Description |
|---|---|
| A | Display full name of the day of the week (e.g., Wednesday). |
| a | Display the three-character name of the day of the week (e.g., Wed). |
| B | Display full name of the month (e.g., March). |
| b | Display the three-character short name of the month (e.g., Mar). |
| d | Display the day of the month with two digits, padding with leading zeros as necessary (e.g., 03). |
| m | Display the month with two digits, padding with leading zeros as necessary (e.g., 07). |

**Fig. G.7** | Date formatting conversion suffix characters. (Part 1 of 2.)

| Conversion suffix character | Description |
|---|---|
| Y | Display the year with four digits (e.g., 2004). |
| y | Display the last two digits of the year with leading zeros (e.g., 04). |
| j | Display the day of the year with three digits, padding with leading zeros as necessary (e.g., 016). |

Fig. G.7 | Date formatting conversion suffix characters. (Part 2 of 2.)

| Conversion suffix character | Description |
|---|---|
| H | Display hour in 24-hour clock with a leading zero as necessary (e.g., 16). |
| I | Display hour in 12-hour clock with a leading zero as necessary (e.g., 04). |
| k | Display hour in 24-hour clock without leading zeros (e.g., 16). |
| l | Display hour in 12-hour clock without leading zeros (e.g., 4). |
| M | Display minute with a leading zero as necessary (e.g., 06). |
| S | Display second with a leading zero as necessary (e.g., 05). |
| Z | Display the abbreviation for the time zone (e.g., EST stands for Eastern Standard Time, which is 5 hours behind Greenwich Mean Time). |
| p | Display morning or afternoon marker in lowercase (e.g., pm). |
| P | Display morning or afternoon marker in uppercase (e.g., PM). |

Fig. G.8 | Time formatting conversion suffix characters.

Figure G.9 uses the conversion characters t and T with the conversion suffix characters to display dates and times in various formats. Conversion character t requires the corresponding argument to be a date or time of type long, Long, Calendar (package java.util) or Date (package java.util)—objects of each of these classes can represent dates and times. Class Date is preferred for this purpose because some constructors and methods in class Date are replaced by those in class Calendar.

```java
// Fig. G.9: DateTimeTest.java
// Formatting dates and times with conversion characters t and T.
import java.util.Calendar;

public class DateTimeTest
{
   public static void main( String[] args )
   {
      // get current date and time
      Calendar dateTime = Calendar.getInstance();
   }
}
```

Fig. G.9 | Formatting dates and times with conversion characters t and T. (Part 1 of 2.)

```java
// printing with conversion characters for date/time compositions
System.out.printf( "%tc%n", dateTime );
System.out.printf( "%tF%n", dateTime );
System.out.printf( "%tD%n", dateTime );
System.out.printf( "%tR%n", dateTime );
System.out.printf( "%tT%n", dateTime );
System.out.printf( "%t%n", dateTime );

// printing with conversion characters for date
dateTime );
System.out.printf( "%1$tA, %1$tB %1$td, %1$tY%n", dateTime );
System.out.printf( "%1$TA, %1$TB %1$Td, %1$TY%n", dateTime );
System.out.printf( "%1$ta, %1$tb %1$te, %1$ty%n", dateTime );

// printing with conversion characters for time
System.out.printf( "%1$tk:%1$tM:%1$tS%n", dateTime );
System.out.printf( "%1$tZ %1$tI:%1$tM:%1$tS %1$tP%n", dateTime );
} // end main
} // end class DateTimeTest
```

```
Wed Feb 25 15:00:22 EST 2009
2009-02-25
02/25/09
03:00:22 PM
15:00:22
Wednesday, February 25, 2009
WEDNESDAY, FEBRUARY 25, 2009
Wed, Feb 25, '09
15:00:22
EST 03:00:22 PM
```

Fig. G.9 | Formatting dates and times with conversion characters t and T. (Part 2 of 2.)

Line 10 invokes static method getInstance of Calendar to obtain a calendar with the current date and time. Lines 13–17, 20–22 and 25–26 use this Calendar object in printf statements as the value to be formatted with conversion character t. Lines 20–22 and 25–26 use the optional argument index (“1$”) to indicate that all format specifiers in the format string use the first argument to the format string in the argument list. You’ll learn more about argument indices in Section G.11. Using the argument index eliminates the need to repeatedly list the same argument.

## G.8 Other Conversion Characters

The remaining conversion characters are b, B, h, H, % and n. These are described in Fig. G.10. Lines 9–10 of Fig. G.11 use %b to print the value of boolean (or Boolean) values false and true. Line 11 assigns a String to %b, which returns true because it’s not null. Line 12 assigns a null object to %b, which displays FALSE because test is null. Lines 13–14 use %h to print the string representations of the hash-code values for strings “hello” and “Hello”. These values could be used to store or locate the strings in a hashtable or HashMap (both discussed in Chapter 20, Generic Collections). The hash-code values for these two strings differ, because one string starts with a lowercase letter and
