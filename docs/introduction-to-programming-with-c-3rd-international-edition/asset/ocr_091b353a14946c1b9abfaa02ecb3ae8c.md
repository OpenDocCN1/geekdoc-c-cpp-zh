```
25      cout << "The grade is ";
26      printGrade(score);
27
28      return 0;
29   }
```

![](bbox=[0.103, 0.173, 0.735, 0.223])

The printGrade function is a void function. It does not return any value. A call to a void function must be a statement. So, it is invoked as a statement in line 26 in the main function. Like any C++ statement, it is terminated with a semicolon.

To see the differences between a void and a value-returning function, let us redesign the printGrade function to return a value. We call the new function that returns the grade, as shown in Listing 6.3, getGrade.

# LISTING 6.3 TestReturnGradeFunction.cpp

```
1  #include <iostream>
2  using namespace std;
3
4  // Return the grade for the score
5  char getGrade(double score)
6  {
7      if (score >= 90.0)
8          return 'A';
9      else if (score >= 80.0)
10         return 'B';
11     else if (score >= 70.0)
12         return 'C';
13     else if (score >= 60.0)
14         return 'D';
15     else
16         return 'F';
17 }
18
19 int main()
20 {
21     cout << "Enter a score: ";
22     double score;
23     cin >> score;
24
25     cout << "The grade is ";
26     cout << getGrade(score) << endl;
27
28     return 0;
29 }
```

![](bbox=[0.103, 0.803, 0.735, 0.863])

The getGrade function defined in lines 5–17 returns a character grade based on the numeric score value. The caller invokes this function in line 26.

The getGrade function can be invoked by a caller wherever a character may appear. The printGrade function does not return any value. It must be invoked as a statement.