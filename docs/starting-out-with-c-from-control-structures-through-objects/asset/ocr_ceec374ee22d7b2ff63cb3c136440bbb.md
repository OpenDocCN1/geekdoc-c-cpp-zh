```
public:
// Constructor
Tree()
{
 objectCount++;
}
// Accessor function for objectCount
int getObjectCount() const
{
 return objectCount;
}
};
// Definition of the static member variable, written
// outside the class.
int Tree::objectCount = 0;
```

First, notice in line 5 the declaration of the static member variable named objectCount: A static member variable is created by placing the key word static before the variable's data type. Also notice that in line 18 we have written a definition statement for the objectCount variable, and that the statement is outside the class declaration. This external definition statement causes the variable to be created in memory, and is required. In line 18 we have explicitly initialized the objectCount variable with the value 0. We could have left out the initialization because C++ automatically stores 0 in all uninitialized static member variables. It is a good practice to initialize the variable anyway, so it is clear to anyone reading the code that the variable starts out with the value 0.

Next, look at the constructor in lines 8 and 9. In line 9 the ++ operator is used to increment objectCount. Each time an instance of the Tree class is created, the constructor will be called and the objectCount member variable will be incremented. As a result, the objectCount member variable will contain the number of instances of the Tree class that have been created. The getObjectCount function, in lines 12 and 13, returns the value in objectCount. Program 14-1 demonstrates this class.

# Program 14-1

```
// This program demonstrates a static member variable.
#include <iostream>
#include "Tree.h"

using namespace std;

int main()
{
 // Define three Tree objects.
 Tree oak;
 Tree elm;
 Tree pine;

 // Display the number of Tree objects we have.
 cout << "We have " << pine.getObjectCount()
 << " trees in our program\n";
 return 0;
}
```

# Program Output

We have 3 trees in our program!