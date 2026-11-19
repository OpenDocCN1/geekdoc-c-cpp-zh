```
// Display result
cout << "Fahrenheit " << fahrenheit << " is " <<
celsius << " in Celsius" << endl;

return 0;
}
```

Enter a degree in Fahrenheit: 100
Fahrenheit 100 is 37.7778 in Celsius

| Line# | fahrenheit | celsius |
| :--- | :--- | :--- |
| 7 | undefined | |
| 9 | 100 | |
| 12 | | 37.7778 |

Be careful when applying division. Division of two integers yields an integer in C++, 5 / 9 is translated to 5.0 / 9 instead of 5 / 9 in line 12, because 5 / 9 yields 0 in C++.

# 2.19 How would you write the following arithmetic expression in C++?

+   a. \frac{4}{3(r + 34)} - 9(a + bc) + \frac{3 + d(2 + a)}{a + bd}
+   b. 5.5 \times (r + 2.5)^{2x + 1}

# 2.10 Case Study: Displaying the Current Time

*You can invoke the time(0) function to return the current time.*

The problem is to develop a program that displays the current time in GMT (Greenwich Mean Time) in the format hour:minute:second, such as 13:19:8.

The time(0) function, in the ctime header file, returns the current time in seconds elapsed since the time 00:00:00 on January 1, 1970 GMT, as shown in Figure 2.1. This time is known as the UNIX epoch. The epoch is the point when time starts. 1970 was the year when the UNIX operating system was formally introduced.

![](bbox=[0.11, 0.8, 0.72, 0.88])

**FIGURE 2.1** Invoking time(0) returns the number of seconds since the Unix epoch.