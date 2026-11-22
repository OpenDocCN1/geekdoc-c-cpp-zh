Contrast the program in Figure 8-15 with the one in Figure 8-17. In Figure 8-17, a createHouse() function is called six times. Within the function, a House is instantiated, an “End of function” message displays, and, when the function ends, the House is destroyed. In this example’s output, shown in Figure 8-18, you can see that the constructor and destructor are called in sequence—once for each new House that is created with each new call to the createHouse() function.

```
#include<iostream>
using namespace std;
int main()
{
   void createHouse();
   int x;
   for(x = 0; x < 6; ++x)
      createHouse();
   return 0;
}
void createHouse()
{
   House aHouse;
   cout << "End of function" << endl;
}
```

Figure 8-17 A main() function that calls a House-creating function six times

![](bbox=[0.02, 0.53, 0.42, 0.78])

Figure 8-18 Output of program in Figure 8-17

Examine the differences in the output shown in Figures 8-16 and 8-18. In Figure 8-16, you can see that all six objects are created, and then, at the end of the function, all the objects are destroyed. In Figure 8-18, each time the createHouse() function is called, an object is created, and then almost immediately destroyed. Examining these two figures and the functions that generated them will help you to understand when constructors and destructors are called.