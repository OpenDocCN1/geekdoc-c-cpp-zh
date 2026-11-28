# Program 3-31

```
1 // This program demonstrates using random numbers when a
2 // "seed" is provided for the random number generator.
3 #include <iostream>
4 #include <cstdlib> // Header file needed to use srand and rand
5 using namespace std;
6
7 int main()
8 {
9 unsigned seed; // Random generator seed
10
11 // Get a "seed" value from the user
12 cout << "Enter a seed value: ";
13 cin >> seed;
14
15 // Set the random generator seed before calling rand()
16 srand(seed);
17
18 // Now generate and print three random numbers
19 cout << rand() << " " << " ";
20 cout << rand() << " " << " ";
21 cout << rand() << endl;
22
23 return 0;
24 }
```

# Program Output with Example Input Shown in Bold

| Run 1: | Run 2: |
|---|---|
| Enter a seed value: **19**[Enter] | Enter a seed value: **171**[Enter] |
| 100 15331 209 | 597 10689 28587 |

As you can see from the Program 3-31 output, each time the program is run with a different seed, a different stream of random numbers is generated. However, if we run the program a third time using 19 or 171 as the seed again, we will get exactly the same numbers we did the first time.

**NOTE:** The stream of random numbers generated on your computer system may be different.

Notice that on line 13 of Program 3-31 cin is used to get a value from the user for the random number generator seed. Another common practice for getting a seed value is to call the time function, which is part of the C++ standard library. This function returns the number of seconds that have elapsed since midnight, January 1, 1970, so it will provide a different seed value each time the program is run. Program 3-32 illustrates the use of the time function, which appears on line 13 of the program. Notice that when you call it, you must pass 0 as an argument. Notice also that Program 3-32 has a new header file, ctime, which is included on line 5. This header file is needed to use time.