
```java
import java.util.Scanner;

public class WordTypeCount
{
   public static void main( String[] args )
   {
      // create HashMap to store String keys and Integer values
      Map< String, Integer > myMap = new HashMap< String, Integer >();

      createMap( myMap ); // create map based on user input
      displayMap( myMap ); // display map content
   } // end main

   // create map from user input
   private static void createMap( Map< String, Integer > map )
   {
      Scanner scanner = new Scanner( System.in ); // create scanner
      System.out.print( "Enter a string: " ); // prompt for user input
      String input = scanner.nextLine();

      // tokenize the input
      String[] tokens = input.split( " " );

      // processing input text
      for ( String token : tokens )
      {
         String word = token.toLowerCase(); // get lowercase word

         // if the map contains the word
         if ( map.containsKey( word ) ) // is word in map
         {
            int count = map.get( word ); // get current count
            map.put( word, count + 1 ); // increment count
         } // end if
         else
            map.put( word, 1 ); // add new word with a count of 1 to map
      } // end for
   } // end method createMap

   // display map content
   private static void displayMap( Map< String, Integer > map )
   {
      Set< String > keys = map.keySet(); // get keys

      // sort keys
      TreeSet< String > sortedKeys = new TreeSet< String >( keys );

      System.out.print( "\n\ncontains:\nMap key\tValue" );

      // generate output for each key in map
      for ( String key : sortedKeys )
         System.out.printf( "%-10s%10s%n", key, map.get( key ) );
   }
```

Fig. 20.18 Program counts the number of occurrences of each word in a String. (Part 2 of 3).

```java
System.out.printf(
   "%nsize: %d%nIsEmpty: %b%n", map.size(), map.isEmpty() );
} // end method displayMap
} // end class WordTypeCount
```

![](img/7bdfb16b216e105fe58410de9f72b932_899_0.png)

### Fig. 20.18 | Program counts the number of occurrences of each word in a String. (Part 3 of 3.)

Line 14 creates an empty HashMap with a default initial capacity (16 elements) and a default load factor (0.75)—these defaults are built into the implementation of HashMap. HashMap is a generic class that takes two type arguments—the type of key (i.e., String) and the type of value (i.e., Integer). Recall that the type arguments passed to a generic class must be reference types, hence the second type argument is Integer, not int.

Line 16 calls method createMap (lines 21–44), which uses a map to store the number of occurrences of each word in the sentence. Line 25 obtains the user input, and line 28 tokenizes it. The loop in lines 31–43 converts the next token to lowercase letters (line 33), then calls Map method containsKey (line 36) to determine whether the word is in the map (and thus has occurred previously in the string). If the Map does not contain a mapping for the word, line 42 uses Map method put to create a new entry in the map, with the word as the key and an Integer object containing 1 as the value. Autoboxing occurs when the program passes integer 1 to method put, because the map stores the number of occurrences of the word as an Integer. If the word does exist in the map, line 38 uses Map method get to obtain the key’s associated value (the count) in the map. Line 39 increments that value and uses put to replace the key’s associated value in the map. Method put returns the key’s prior associated value, or null if the key was not in the map.

Method displayMap (lines 47–62) displays all the entries in the map. It uses HashMap method keySet (line 49) to get a set of the keys. The keys have type String in the map, so method keySet returns a generic type Set with type parameter specified to be String. Line 52 creates a TreeSet of the keys, in which the keys are sorted. The loop in lines 57–58 accesses each key and its value in the map. Line 58 displays each key and its value using format specifier %-10s to left justify each key and format specifier %10s to right justify each value. The keys are displayed in ascending order. Line 61 calls Map method size to get the number of key-value pairs in the map. Line 61 also calls Map method isEmpty, which returns a boolean indicating whether the Map is empty.

## 20.12 Properties Class

A Properties object is a persistent Hashtable that normally stores key/value pairs of strings—assuming that you use methods setProperty and getProperty to manipulate the table rather than inherited Hashtable methods put and get. By "persistent," we mean that the Properties object can be written to an output stream (possibly a file) and read back in through an input stream. A common use of Properties objects in prior versions of Java was to maintain application-configuration data or user preferences for applications. [Note: The Preferences API (package java.util.prefs) is meant to replace this particular use of class Properties but is beyond the scope of this book. To learn more, visit bit.ly/JavaPreferences.]

Class Properties extends class Hashtable<Object, Object>. Figure 20.19 demonstrates several methods of class Properties.

```java
// Fig. 20.19: PropertiesTest.java
// Demonstrates class Properties of the java.util package.
import java.io.FileOutputStream;
import java.io.FileInputStream;
import java.io.IOException;
import java.util.Properties;
import java.util.Set;

public class PropertiesTest
{
   public static void main( String[] args )
   {
      Properties table = new Properties(); // create Properties table

      // set properties
      table.setProperty( "color", "blue" );
      table.setProperty( "width", "200" );

      System.out.print( "\nAfter setting properties" );
      listProperties( table ); // display property values

      // replace property value
      table.setProperty( "color", "red" );

      System.out.print( "\nAfter replacing properties" );
      listProperties( table ); // display property values

      saveProperties( table ); // save properties
   }
```

```java
table.clear(); // empty table

System.out.println( "After clearing properties" );
listProperties( table ); // display property values

loadProperties( table ); // load properties

// get value of property color
Object value = table.getProperty( "color" );

// check if value is in table
if ( value != null )
   System.out.printf( "Property color's value is %s%n", value );
else
   System.out.println( "Property color is not in table" );
} // end main

// save properties to a file
private static void saveProperties( Properties props )
{
   // save contents of table
   try
   {
      FileOutputStream output = new FileOutputStream( "props.dat" );
      props.store( output, "Sample Properties" ); // save properties
      output.close();
      System.out.println( "After saving properties" );
      listProperties( props ); // display property values
   } // end try
   catch ( IOException ioException )
   {
      ioException.printStackTrace();
   } // end catch
} // end method saveProperties

// load properties from a file
private static void loadProperties( Properties props )
{
   // load contents of table
   try
   {
      FileInputStream input = new FileInputStream( "props.dat" );
      props.load( input ); // load properties
      input.close();
      System.out.println( "After loading properties" );
      listProperties( props ); // display property values
   } // end try
   catch ( IOException ioException )
   {
      ioException.printStackTrace();
   } // end catch
} // end method loadProperties
```

```java
// output property values
private static void listProperties( Properties props )
{
   Set< Object > keys = props.keySet(); // get property names

   // output name/value pairs
   for ( Object key : keys )
   {
      System.out.printf(
         "%s:%s%n", key, props.getProperty( ( String ) key ) );
   }

   System.out.println(); // end method listProperties
} // end class PropertiesTest
```

After setting properties
color blue
width 200

After replacing properties
color red
width 200

After saving properties
color red
width 200

After clearing properties

After loading properties
color red
width 200

Property color's value is red

### Fig. 20.19 | Properties class of package java.util. (Part 3 of 3).

Line 13 uses the no-argument constructor to create an empty Properties table with no default properties. Class Properties also provides an overloaded constructor that receives a reference to a Properties object containing default property values. Lines 16 and 17 call class Properties method setProperty to store a value for the specified property. If the key does not exist in the table, setProperty returns null; otherwise, it returns the previous value for that key.

Line 38 calls Properties method getProperty to locate the value associated with the specified key. If the key is not found in this Properties object, getProperty returns null. An overloaded version of this method receives a second argument that specifies the default value to return if getProperty cannot locate the key.

Line 54 calls Properties method store to save the Properties object's contents to the OutputStream specified as the first argument (in this case, a FileOutputStream). The second argument, a String, is a description written into the file. Properties method list, which takes a PrintStream argument, is useful for displaying the list of properties.

Line 72 calls Properties method load to restore the contents of the Properties object from the InputStream specified as the first argument (in this case, a FileInput-
