```
cout << n << endl;
n++;
}
return 0;
}
```

```
35. if (x < 0)
{
x = 7;
cout << "x is now positive.";
}
else
{
x = -7;
cout << "x is now negative.";
}
```

36. The first line is a comment and is not executed. So the entire output is just the following line:
Self-Test Exercise

```
37. #include <iostream>
using namespace std;
int main()
{
const double LITERS_PER_GALLON = 3.78533;
double gallons, liters;
cout << "Enter the number of gallons:\n";
cin >> gallons;
liters = gallons*LITERS_PER_GALLON;
cout << "There are " << liters << " in "
<< "gallons.\n";
return 0;
}
```

# PRACTICE PROGRAMS

Practice Programs can generally be solved with a short program that directly applies the programming principles presented in this chapter.

+   1. One kilometer is 0.621 miles. Write a program that will read the distance covered by a car in kilometers and output the distance in miles. It should also display the amount of fuel consumed. Assume that the fuel consumption of the car is 2 liters per mile. Your program should allow the user to repeat this calculation as often as the user wishes.