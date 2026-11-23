# DISPLAY 12.8 Placing a Class in a Namespace—Application Program (part 1 of 2)

```
1 // This is the application file: timedemo.cpp. This program
2 //demonstrates the helping functions in an unnamed namespace.
3
4 #include <iostream>
5 #include "dtime.h"
6 void read_hour(int& the_hour);
7
8 int main( )
9 {
10 using namespace std;
11
12 using namespace dtimesavitch;
13
14 int the_hour;
15 read_hour(the_hour);
16
17 DigitalTime clock(the_hour, 0), old_clock;
18
19 old_clock = clock;
20 clock.advance(15);
21 if (clock == old_clock)
22 cout << "Something is wrong.";
23
24 cout << "you entered " << old_clock << endl;
25 cout << "15 minutes later, the time will be "
26 << clock << endl;
27
28 clock.advance(2, 15);
29 cout << "2 hours and 15 minutes after that\n"
30 << "the time will be "
31 << clock << endl;
32
33 return 0;
34 }
```

If you place the using directives here; then the program behavior will be the same.

This is a different function read_hour than the one in the implementation file dtime.cpp (shown in Display 12.7).

```
35 void read_hour(int& the_hour)
36 {
37 using namespace std;
38
39 cout << "Let's play a time game.\n"
40 << "Let's pretend the hour has just changed.\n"
41 << "You may write midnight as either 0 or 24.\n"
42 << "But I will always write it as 0.\n"
43 << "Enter the hour as a number (0 to 24): ";
44 cin >> the_hour;
45 if (the_hour == 24)
46 the_hour = 0;
47 }
```