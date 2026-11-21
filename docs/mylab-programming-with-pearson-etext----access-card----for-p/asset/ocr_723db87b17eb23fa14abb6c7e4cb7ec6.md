# Stubs and Drivers

Each function should be designed, coded, and tested as a separate unit from
the rest of the program. This is the essence of the top-down design strategy.
When you treat each function as a separate unit, you transform one big
task into a series of smaller, more manageable tasks. But how do you test a
function outside of the program for which it is intended? You write a special
program to do the testing. For example, Display 5.10 shows a program to test
the function get_input, which was used in the program in Display 5.9.

# DISPLAY 5.10 Driver Program (part 1 of 2)

```
1 //Driver program for the function get_input.
2 #include <iostream>
3 void get_input(double& cost, int& turnover);
4 //Precondition: User is ready to enter values correctly.
5 //Postcondition: The value of cost has been set to the
6 // wholesale cost of one item. The value of turnover has been
7 // set to the expected number of days until the item is sold.
8 int main( )
9 {
10 using namespace std;
11 double wholesale_cost;
12 int shelf_time;
13 char ans;
14 cout.setf(ios::fixed);
15 cout.setf(ios::showpoint);
16 cout.precision(2);
17 do
18 {
19 get_input(wholesale_cost, shelf_time);
20 cout << "Wholesale cost is now $"
21 << wholesale_cost << endl;
22 cout << "Days until sold is now "
23 << shelf_time << endl;
24 cout << "Test again?"
25 << " (Type y for yes or n for no): ";
26 cin >> ans;
27 cout << endl;
28 } while (ans == 'y' || ans == 'Y');
29 return 0;
30 }
```