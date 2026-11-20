value. Method binarySearch determines this negative value by first calculating the insertion point and making its sign negative. Then, binarySearch subtracts 1 from the insertion point to obtain the return value, which guarantees that method binarySearch returns positive numbers (>= 0) if and only if the object is found. If multiple elements in the list match the search key, there's no guarantee which one will be located first. Figure 20.12 uses method binarySearch to search for a series of strings in an ArrayList.

```
// Fig. 20.12: BinarySearchTest.java
// Collections method binarySearch.
import java.util.List;
import java.util.Arrays;
import java.util.Collections;
import java.util.ArrayList;

public class BinarySearchTest
{
   public static void main( String[] args )
   {
      // create an ArrayList< String > from the contents of colors array
      String[] colors = { "red", "white", "blue", "black", "yellow",
         "purple", "tan", "pink" };
      List< String > list = new ArrayList< String >(
         Arrays.asList( colors ) );

      Collections.sort( list ); // sort the ArrayList
      System.out.printf( "Sorted ArrayList: %s%n", list );

      // search results for various values
      printSearchResults( list, colors[ 3 ] ); // first item
      printSearchResults( list, colors[ 0 ] ); // middle item
      printSearchResults( list, colors[ 7 ] ); // last item
      printSearchResults( list, "aqua" ); // below lowest
      printSearchResults( list, "gray" ); // does not exist
      printSearchResults( list, "teal" ); // does not exist
   } // end main

   // perform search and display result
   private static void printSearchResults(
      List< String > list, String key )
   {
      int result = 0;

      System.out.printf( "%nSearching for: %s%n", key );
      result = Collections.binarySearch( list, key );

      if ( result > 0 )
         System.out.printf( "Found at index %d%n", result );
      else
         System.out.printf( "Not Found (%d)%n", result );
   } // end method printSearchResults
} // end class BinarySearchTest
```