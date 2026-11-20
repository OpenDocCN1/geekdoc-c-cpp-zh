```
```java
// get input from user
System.out.print(
"Please enter an integer value (-1 to quit): ");
searchInt = input.nextInt(); // read an int from user
System.out.printIn();

// repeatedly input an integer; -1 terminates the program
while ( searchInt != -1 )
{
   // use binary search to try to find integer
   position = binarySearch.binarySearch( searchInt );

   // return value of -1 indicates integer was not found
   if ( position == -1 )
      System.out.printf( "The integer " + searchInt +
      " was not found.\n" );
   else
      System.out.printf( "The integer " + searchInt +
      " was found in position " + position + ".\n" );

   // get input from user
   System.out.print(
   "Please enter an integer value (-1 to quit): ");
   searchInt = input.nextInt(); // read an int from user
   System.out.printIn();
} // end while
} // end main
} // end class BinarySearchTest
```
```

```
```
13 23 24 34 35 36 38 42 47 51 68 74 75 85 97
Please enter an integer value (-1 to quit): 23
13 23 24 34 35 36 42 47 51 68 74 75 85 97
13 23 24 34 35 36 38 *
13 23 24 *
*
The integer 23 was found in position 1.
Please enter an integer value (-1 to quit): 75
13 23 24 34 35 36 38 42 47 51 68 74 75 85 97
   47 51 68 74 75 85 97
      75 85 97
         *
      75
         *
The integer 75 was found in position 12.
```
```

Fig. 19.5 | Use binary search to locate an item in an array (* in the output marks the middle element). (Part 2 of 3).