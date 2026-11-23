```
int n = 1;
grade = compute_grade(n);
while ((grade < 90) && (n < number_of_students))
{
    n++;
    grade = compute_grade(n);
}
if (grade >= 90)
    cout << "Student number " << n << " may be a tutor.\n"
        << "This student has a score of " << grade << endl;
else
    cout << "No student has a high score.";
```

![](bbox=[0.07, 0.31, 0.16, 0.37])

# Nested Loops

The program in Display 3.15 was designed to help track the reproduction rate of the green-necked vulture, an endangered species. In the district where this vulture survives, conservationists annually perform a count of the number of eggs in green-necked vulture nests. The program in Display 3.15 takes the reports of each of the conservationists in the district and calculates the total number of eggs contained in all the nests they observed.

Each conservationist's report consists of a list of numbers. Each number is the count of the number of eggs observed in one green-necked vulture nest. The void function named get_one_total reads in the report of one conservationist and calculates the total number of eggs found by this conservationist. The list of numbers for each conservationist has a negative number added to the end of the list. This serves as a sentinel value. The function call to get_one_total is included in a for loop so that this function is called once for each conservationist report.

The body of a loop may contain any kind of statement, so it is possible to have loops nested within loops (as well as eggs nested within nests). The program in Display 3.15 contains a loop within a loop. The nested loop in Display 3.15 is executed once for each value of count from 1 to number_of_reports. For each such iteration of the outer for loop there is one complete execution of the inner while loop. In Chapter 4 we'll use subroutines to make the program in Display 3.15 more readable.

# DISPLAY 3.15 Explicitly Nested Loops (part 1 of 2)

```
1 //Determines the total number of green-necked vulture eggs
2 //counted by all conservationists in the conservation district.
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8     cout << "This program tallies conservationist reports\n"
9         << "on the green-necked vulture.\n"
```