```
public static void main( String[] args )
{
   Time2 t1 = new Time2(); // 00:00:00
   Time2 t2 = new Time2( 2 ); // 02:00:00
   Time2 t3 = new Time2( 21, 34 ); // 21:34:00
   Time2 t4 = new Time2( 12, 25, 42 ); // 12:25:42
   Time2 t5 = new Time2( t4 ); // 12:25:42

   System.out.println( "Constructed with:" );
   System.out.println( "t1: all arguments defaulted" );
   System.out.println( "" + t1.toUniversalString() );
   System.out.println( "" + t1.toString() );

   System.out.println();

   System.out.println( "t2: hour specified; minute and second defaulted" );
   System.out.println( "" + t2.toUniversalString() );
   System.out.println( "" + t2.toString() );

   System.out.println();

   System.out.println( "t3: hour and minute specified; second defaulted" );
   System.out.println( "" + t3.toUniversalString() );
   System.out.println( "" + t3.toString() );

   System.out.println();

   System.out.println( "t4: hour, minute and second specified" );
   System.out.println( "" + t4.toUniversalString() );
   System.out.println( "" + t4.toString() );

   System.out.println();

   System.out.println( "t5: Time2 object t4 specified" );
   System.out.println( "" + t5.toUniversalString() );
   System.out.println( "" + t5.toString() );

   System.out.println();

   // attempt to initialize t6 with invalid values
   try
   {
      Time2 t6 = new Time2( 27, 74, 99 ); // invalid values
      // end try
   catch ( IllegalArgumentException e )
   {
      System.out.println( "\nException while initializing t6: %s\n",
         e.getMessage() );
   } // end catch
   } // end main
} // end class Time2Test
```

```
Constructed with:
t1: all arguments defaulted
00:00:00
12:00:00 AM
t2: hour specified; minute and second defaulted
02:00:00
2:00:00 AM
```

# Fig. 8.6 | Overloaded constructors used to initialize Time2 objects. (Part 2 of 3.)