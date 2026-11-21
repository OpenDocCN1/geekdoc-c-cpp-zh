```
int main()
{
   int widthValue = 4;
   char sentence[ 10 ];

   cout << "Enter a sentence:" << endl;
   cin.width( 5 ); // Input only 5 characters from sentence

   // set field width, then display characters based on that width
   while ( cin >> sentence )
   {
      cout.width( widthValue++ );
      cout << sentence << endl;
      cin.width( 5 ); // Input 5 more characters from sentence
   } // end while

   // end main
```

![](bbox=[0.09, 0.35, 0.91, 0.58])

Fig. 13.10 | width member function of class ios_base. (Part 2 of 2.)

# 13.6.4 User-Defined Output Stream Manipulators

You can create your own stream manipulators. Figure 13.11 shows how to create and use new nonparameterized stream manipulators bel (lines 8–11), carriageReturn (lines 14–17), tab (lines 20–23) and endline (lines 27–30). For output stream manipulators, the return type and parameter must be of type ostream&. When line 35 inserts the endl manipulator \n in the output stream, function endline is called and line 29 outputs the escape sequence \n and the flush manipulator (which flushes the output buffer) to the standard output stream cout. Similarly, when lines 35–44 insert the manipulators tab, bel and carriageReturn in the output stream, their corresponding functions—tab (line 20), bel1 (line 8) and carriageReturn (line 14) are called, which in turn output various escape sequences.

```
// Fig. 13.11: fig13_11.cpp
// Creating and testing user-defined, nonparameterized
// stream manipulators.
#include <iostream>
using namespace std;
```

Fig. 13.11 | User-defined, nonparameterized stream manipulators. (Part 1 of 2.)