In summary, there are seven key points to remember about arrays of objects.

+   1. The elements of arrays can be objects.
+   2. If you do not use an initialization list when an array of objects is created, the default constructor will be invoked for each object in the array.
+   3. It is not necessary that all objects in the array use the same constructor.
+   4. If you do use an initialization list when an array of objects is created, the correct constructor will be called for each object, depending on the number and type of arguments used.
+   5. If a constructor requires more than one argument, the initializer must take the form of a constructor function call.
+   6. If there are fewer initializer calls in the list than there are objects in the array, the default constructor will be called for all the remaining objects.
+   7. It is best to always provide a default constructor; but if there is none you must be sure to furnish an initializer for every object in the array.

These seven statements also apply to arrays of structures, which we will look at more closely in the next few pages.

# Checkpoint

+   8.30 True or false: The default constructor is the only constructor that may be called for objects in an array of objects.
+   8.31 True or false: All elements in an array of objects must use the same constructor.
+   8.32 What will the following program display on the screen?

```
#include <iostream>
using namespace std;

class Tank
{
   private:
      int gallons;
   public:
      Tank()
      { gallons = 50; }
      Tank(int gal)
      { gallons = gal; }
      int getGallons()
      { return gallons; }
};

int main ()
{
   Tank storage[3] = { 10, 20 };

   for (int index = 0; index < 3; index++)
      cout << storage[index].getGallons() << endl;
   return 0;
}
```