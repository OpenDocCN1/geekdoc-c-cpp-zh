It’s important to note that you cannot initialize a structure member in the declaration of the structure. For instance, the following declaration is illegal:

```
// Illegal structure declaration
struct CityInfo
{
    char cityName[30] = "Asheville"; // Error!
    char state[3] = "NC"; // Error!
    long population = 50000; // Error!
    int distance = 28; // Error!
};
```

Remember that a structure declaration doesn’t actually create the member variables. It only declares what the structure “looks like.” The member variables are created in memory when a structure variable is defined. Because no variables are created by the structure declaration, there’s nothing that can be initialized there.

![](bbox=[0.15, 0.35, 0.18, 0.38])

# Checkpoint

+   11.1 Write a structure declaration to hold the following data about a savings account:
+   Account Number (15-element character string)
+   Account Balance (double)
+   Interest Rate (double)
+   Average Monthly Balance (double)

+   11.2 Write a definition statement for a variable of the structure you declared in question 11.1. Initialize the members with the following data:
+   Account Number: ACZ42137-B12-7
+   Account Balance: $4512.59
+   Interest Rate: 4%
+   Average Monthly Balance: $4217.07

+   11.3 The following program skeleton, when complete, asks the user to enter these data about his or her favorite movie:
+   Name of movie
+   Name of the movie’s director
+   Name of the movie producer
+   The year the movie was released
+   Complete the program by declaring the structure that holds this data, defining a structure variable, and writing the individual statements necessary.

```
#include <iostream>
using namespace std;

// Write structure declaration here to hold the movie data.

int main()
{
    // define the structure variable here.
}
```