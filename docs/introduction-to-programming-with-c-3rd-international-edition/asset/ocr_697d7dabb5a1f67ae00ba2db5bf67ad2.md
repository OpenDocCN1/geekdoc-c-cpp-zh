```
14     cout << "Tuition will be doubled in " << year << " years" << endl;
15     cout << setprecision(2) << fixed << showpoint << "
16     "Tuition will be $" << tuition << " in "
17     << year << " years" << endl;
18
19     return 0;
20
21 }
```

![](bbox=[0.27, 0.22, 0.89, 0.26])

The while loop (lines 9-13) is used to repeatedly compute the tuition for a new year. The loop terminates when tuition is greater than or equal to 20000.

# 5.8.3 Case Study: Monte Carlo Simulation

Monte Carlo simulation uses random numbers and probability to solve problems. This method has a wide range of applications in computational mathematics, physics, chemistry, and finance. This section gives an example of using Monte Carlo simulation for estimating \(\pi\).

To estimate \(\pi\) using the Monte Carlo method, draw a circle with its bounding square as shown below:

![](bbox=[0.48, 0.45, 0.65, 0.57])

Assume the radius of the circle is 1. Therefore, the circle area is \(\pi\) and the square area is 4. Randomly generate a point in the square. The probability for the point to fall in the circle is circleArea / squareArea = \(\pi\) / 4.
Write a program that randomly generates 1,000,000 points in the square and let numberOfHits denote the number of points that fall in the circle. Thus, numberOfHits is approximately 1000000 * (\(\pi\) / 4). \(\pi\) can be approximated as 4 * numberOfHits / 1000000. The complete program is shown in Listing 5.12.

# LISTING 5.12 MonteCarloSimulation.cpp

```
1 #include <iostream>
2 #include <cstdlib>
3 #include <ctime>
4
5 using namespace std;
6
7 int main()
8 {
9     const int NUMBER_OF_TRIALS = 1000000;
10     int numberOfHits = 0;
11     srand(time(0));
12
13     for (int i = 0; i < NUMBER_OF_TRIALS; i++)
14     {
15         double x = rand() * 2.0 / RAND_MAX - 1;
```