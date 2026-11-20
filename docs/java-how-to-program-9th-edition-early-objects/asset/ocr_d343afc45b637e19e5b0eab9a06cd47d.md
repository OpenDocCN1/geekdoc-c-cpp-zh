```
9
10 // test indexOf to locate a character in a string
11 System.out.printf(
12 "'c' is located at index %d%n", letters.indexOf( 'c' ) );
13 System.out.printf(
14 "'a' is located at index %d%n", letters.indexOf( 'a', 1 ) );
15 System.out.printf(
16 "'$' is located at index %d%n%n", letters.indexOf( '$' ) );
17 // test lastIndexOf to find a character in a string
18 System.out.printf( "Last 'c' is located at index %d%n",
19 letters.lastIndexOf( 'c' ) );
20 System.out.printf( "Last 'a' is located at index %d%n",
21 letters.lastIndexOf( 'a', 25 ) );
22 System.out.printf( "Last '$' is located at index %d%n%n",
23 letters.lastIndexOf( '$' ) );
24 // test indexOf to locate a substring in a string
25 System.out.printf( "\"def\" is located at index %d%n",
26 letters.indexOf( "def" ) );
27 System.out.printf( "\"def\" is located at index %d%n",
28 letters.indexOf( "def", 7 ) );
29 System.out.printf( "\"hello\" is located at index %d%n%n",
30 letters.indexOf( "hello" ) );
31 // test lastIndexOf to find a substring in a string
32 System.out.printf( "Last \"def\" is located at index %d%n",
33 letters.lastIndexOf( "def" ) );
34 System.out.printf( "Last \"def\" is located at index %d%n",
35 letters.lastIndexOf( "def", 25 ) );
36 System.out.printf( "Last \"hello\" is located at index %d%n",
37 letters.lastIndexOf( "hello" ) );
38 } // end main
39 } // end class StringIndexMethods
```

![](bbox=[0.13, 0.63, 0.88, 0.85])

# Fig. 16.5 | String-searching methods indexOf and lastIndexOf. (Part 2 of 2.)

All the searches in this example are performed on the String letters (initialized with "abcdefghijklmabcdefghijklm"). Lines 11–16 use method indexOf to locate the first