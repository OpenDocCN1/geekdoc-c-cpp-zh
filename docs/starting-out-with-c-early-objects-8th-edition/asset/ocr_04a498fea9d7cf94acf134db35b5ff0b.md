```
class FeetInches
{
   private:
      int feet;
      int inches;
   public:
      FeetInches(int f, int i)
      {
         feet = f;
         inches = i;
      }
   // type conversion operator
   operator double()
   {
      return feet + inches/12.0;
   }
};
```

This class provides information to the compiler on how to convert a FeetInches object to a double. As a result, the following main function will compile correctly and print 3.5 and 3 when it executes.

```
#include <iostream>
#include "FeetInchesEx.h"
using namespace std;

int main()
{
   FeetInches ftObject(3, 6);
   // use static_cast to convert to double
   double ft = static_cast< double >(ftObject);
   cout << ft;
   // use static_cast to convert to int
   cout << endl << static_cast< int >(ftObject);
   return 0;
}
```

Here we have assumed that the class declaration is stored in the indicated header file. The static cast to double succeeds because of the presence of the type conversion operator, while the cast to int succeeds because the compiler already knows how to convert double to int.

An example of an improper use of static_cast might be instructive. Assuming the same declaration of FeetInches as earlier, the following main function will be rejected by the compiler:

```
int main()
{
   FeetInches ftObject(3, 6);
   // illegal use of static_cast
   char *pInt = static_cast< int * >(&ftObject);
   cout << *pInt;
   return 0;
}
```

The program fails to compile because the compiler has been given no information on how to convert a pointer to a FeetInches object to a pointer to int.