```
36 s1 += s2; // test overloaded concatenation
37 cout << s1;
38
39 // test overloaded string concatenation operator with a C string
40 cout << "\n\ns1 += " to you" yields" << endl;
41 s1 += " to you";
42 cout << "s1 = " << s1 << "\n\n";
43
44 // test substring member function substr
45 cout << "The substring of s1 starting at location 0 for\n"
46 << "14 characters, s1.substr( 0, 14 ), is:\n"
47 << s1.substr( 0, 14 ) << "\n\n";
48
49 // test substr "to-end-of-string" option
50 cout << "The substring of s1 starting at\n"
51 << "location 15, s1.substr(15), is:\n"
52 << s1.substr( 15 ) << endl;
53
54 // test copy constructor
55 string s4( s1 );
56 cout << "\ns4 = " << s4 << "\n\n";
57
58 // test overloaded copy assignment (=) operator with self-assignment
59 cout << "assigning s4 to s4" << endl;
60 s4 = s4;
61 cout << "s4 = " << s4 << endl;
62
63 // test using overloaded subscript operator to create lvalue
64 s1[ 0 ] = 'H';
65 s1[ 6 ] = 'B';
66 cout << "\ns1 after s1[ 0 ] = 'H' and s1[ 6 ] = 'B' is: "
67 << s1 << "\n\n";
68
69 // test subscript out of range with string member function "at"
70 try
71 {
72 cout << "Attempt to assign 'd' to s1.at( 30 ) yields:" << endl;
73 s1.at( 30 ) = 'd'; // ERROR: subscript out of range
74 } // end try
75 catch ( out_of_range &ex )
76 {
77 cout << "An exception occurred: " << ex.what() << endl;
78 } // end catch
79 } // end main
```

```
s1 is "happy"; s2 is " birthday"; s3 is ""
The results of comparing s2 and s1:
s2 == s1 yields false
s2 != s1 yields true
s2 > s1 yields false
s2 < s1 yields true
```