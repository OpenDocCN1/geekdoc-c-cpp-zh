# Figure 10 Movement of a Ball in the Galton Board Array

![](bbox=[0.52, 0.085, 0.65, 0.23])

The following statements initialize the triangular array:

```
int* counts[10];
for (int i = 0; i < 10; i++)
{
   counts[i] = new int[i + 1];
}
```

Note that the first element counts[0] contains a pointer to an array of length 1, and the last element counts[9] contains a pointer to an array of length 10.

Before doing the simulation, let us consider how to print out the values. The element counts[i] points to an array. The element of index j of that array is counts[i][j]

This loop prints all elements in the ith row:

```
for (int j = 0; j < i; j++)
{
   cout << setw(4) << counts[i][j];
}
cout << endl;
```

Now let's simulate a falling ball. The movements to the left and right in Figure 9 correspond to movements to the next row, either straight down or to the right, in Figure 10. More precisely, if the ball is currently at row i and column j, then it will go to row i + 1 and, with a 50 percent chance, either stay in column j or go to column j + 1.

The program below has the details. In the sample program run, notice how 1,000 balls have hit the top peg, and how the bottommost row of pegs approximates a bell-curve distribution.

# ch07/galton.cpp

```
#include <iostream>
#include <iomanip>
#include <cstdlib>
#include <ctime>

using namespace std;

int main()
{
   srand(time(0));

   int* counts[10];

   // Allocate the rows
   for (int i = 0; i < 10; i++)
   {
```