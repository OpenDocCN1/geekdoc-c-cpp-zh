```
```cpp
// This program is menu-driven, which uses the "fall through"
// feature of the switch statement.
#include <iostream>
using namespace std;

int main()
{
   int selection;

   // Display available models and get the user's choice
   cout << "Our TVs come in three sizes:\n";
   cout << "1. The 50, 80, and 100. Which do you want? ";
   cin >> selection;

   // Display the features of the selected model
   cout << "That model has the following features:\n";
   switch (selection)
   {
      case 50: cout << "Picture-in-a-picture.\n";
      case 80: cout << "Stereo sound.\n";
      case 100: cout << "Remote control.\n";
   }
}
```
```