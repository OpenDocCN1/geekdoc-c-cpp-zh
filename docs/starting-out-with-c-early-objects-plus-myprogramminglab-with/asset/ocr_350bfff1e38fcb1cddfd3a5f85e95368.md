# Algorithm Workbench

+   47. Assume a class named `Inventory` keeps track of products in stock for a company. It has member variables `prodID`, `prodDescription`, and `qtyInStock`. Write a constructor that initializes a new `Inventory` object with the values passed as arguments, but which also includes a reasonable default value for each parameter.

+   48. Write a `remove` member function that accepts an argument for a number of units and removes that number of units of an item from inventory. If the operation is completed successfully it should return the number of units remaining in stock for that item. However, if the number of units passed to the function is less than the number of units in stock, it should not make the removal and should return –1 as an error signal.

# Find the Errors

Each of the following declarations, programs, and program segments has errors. Locate as many as you can.

+   49. A)
+   ```cpp
+   struct
+   {
+       int x;
+       double y;
+   };
+   ```
+   B)
+   ```cpp
+   struct Values
+   {
+       string name;
+       int age;
+   };
+   ```

+   50. A)
+   ```cpp
+   struct TwoVals
+   {
+       int a, b;
+   };
+   int main()
+   {
+       TwoVals.a = 10;
+       TwoVals.b = 20;
+       return 0;
+   }
+   ```
+   B)
+   ```cpp
+   #include <iostream>
+   using namespace std;
+   
+   struct ThreeVals
+   {
+       int a, b, c;
+       void ThreeVals()
+       {
+           a = 1; b = 2; c = 3;
+       }
+   };
+   int main()
+   {
+       ThreeVals vals;
+       cout << vals << endl;
+       return 0;
+   }
+   ```