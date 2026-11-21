```
96         day = 1; // first day of new month
97         } // end if
98
99     else // last day of year
100     {
101         +year; // increment year
102         month = 1; // first month of new year
103         day = 1; // first day of new month
104     } // end else
105 } // end function helpIncrement
106
107 // overloaded output operator
108 ostream &operator<<( ostream &output, const Date &d )
109 {
110     static string monthName[ 13 ] = { "", "January", "February",
111         "March", "April", "May", "June", "July", "August",
112         "September", "October", "November", "December" };
113
114 } // end function operator<<
```

# Fig. 10.7 | Date class member- and friend-function definitions. (Part 3 of 3).

```
1 // Fig. 10.8: fig10_08.cpp
2 // Date class test program.
3 #include <iostream>
4 #include "Date.h" // Date class definition
5 using namespace std;
6
7 int main()
8 {
9     Date d1( 12, 27, 2010 ); // December 27, 2010
10     Date d2; // defaults to January 1, 1900
11
12     cout << "d1 is " << d1 << "\nd2 is " << d2;
13     cout << "\n\n" << d1 += 7 << " is " << ( d1 += 7 );
14
15     d2.setDate( 2, 28, 2008 );
16
17     cout << "\n\n" << d2 << " is " << d2;
18     cout << "\n\n" << d2 += 1 << " is " << d2 << " (leap year allows 29th)";
19
20     Date d3( 7, 13, 2010 );
21
22     cout << "\n\nTesting the prefix increment operator:\n"
23     << " d1 is " << d3 << endl;
24     cout << "++d3 is " << ++d3 << endl;
25     cout << " d3 is " << d3 << endl;
26
27     cout << "\n\nTesting the postfix increment operator:\n"
28     << " d3 is " << d3 << endl;
29     cout << "d3++ is " << d3++ << endl;
30     cout << " d3 is " << d3 << endl;
31 } // end main
```

# Fig. 10.8 | Date class test program. (Part 1 of 2).