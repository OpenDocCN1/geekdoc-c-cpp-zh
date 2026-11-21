6.42 (Distance Between Points) Write function distance that calculates the distance between two points (x1,y1) and (x2, y2). All numbers and return values should be of type double.

6.43 What's wrong with the following program?

```
1 // Exercise 6.43: ex06_43.cpp
2 // What is wrong with this program?
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8 int c = 0;
9
10 if ( ( c = cin.get() ) != EOF )
11 {
12 main();
13 cout << c;
14 } // end if
15 } // end main
```

6.44 What does the following program do?

```
1 // Exercise 6.44: ex06_44.cpp
2 // What does this program do?
3 #include <iostream>
4 using namespace std;
5
6 int mystery( int, int ); // function prototype
7
8 int main()
9 {
10 int x = 0;
11
12 int y = 0;
13
14 cout << "Enter two integers: ";
15 cin >> x >> y;
16 cout << "The result is " << mystery( x, y ) << endl;
17 } // end main
18
19 // Parameter b must be a positive integer to prevent infinite recursion
20 int mystery( int a, int b )
21 {
22 if ( 1 == b ) // base case
23 return a;
24 else // recursion step
25 return a * mystery( a, b - 1 );
26 } // end function mystery
```

6.45 After you determine what the program of Exercise 6.44 does, modify the program to function properly after removing the restriction that the second argument be nonnegative.

6.46 (Math Library Functions) Write a program that tests as many of the math library functions in Fig. 6.2 as you can. Exercise each of these functions by having your program print out tables of return values for a diversity of argument values.

6.47 (Find the Error) Find the error in each of the following program segments and explain how to correct it: