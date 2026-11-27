```
// This program demonstrates the MyString class. Be sure to
// compile this program with myString.cpp.
#include <iostream>
#include <cstring>
using namespace std;

int main()
{
   MyString object1("This"), object2("That");

   myString object3("test");   // Call copy constructor.
   myString object4("test");   // Call copy constructor.
   myString object5("only a test.");

   if (object1 == object2)
      cout << "object1 and object2 are the same.\n";
   else
      cout << "object1 and object2 are NOT the same.\n";

   cout << "\nobject1 = " << object1 << endl;
   cout << "object2 = " << object2 << endl;
   cout << "object3 = " << object3 << endl;
   cout << "object4 = " << object4 << endl;
   cout << "object5 = " << object5 << endl << endl;

   object1 = " ";
   object2 = object3;

   cout << object1 << endl;
   cout << object2 << endl;
   cout << object3 << endl;
   cout << object4 << endl;
   cout << object5 << endl;

   cout << "\nPress the Return key to finish.";
   cin.get();
   return 0;
}
```

```
Program Output
Object1: This
Object2: That
Object3: test
Object4: test
Object5: only a test.
String1: This is a test.
String2: This is a test. This is only a test.
```

Figure 12-22 shows how MyString's relational operators can be used to compare strings with the same ease that numeric data types are compared.