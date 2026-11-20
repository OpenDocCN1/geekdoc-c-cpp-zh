contrary, putting these statements in here also means that if you were to remove this code from Box.h because it was no longer required there, CandyBox.h would still compile.

The contents of Ex9_03.cpp are:

![](bbox=[0.04, 0.18, 0.1, 0.22])

```
// Ex9_03.cpp
// Calling a base constructor from a derived class constructor
#include <iostream> // For stream I/O
#include <cstring> // For strLen() and strcpy()
#include "CandyBox.h" // For CBox and CCandyBox
#include <cstd>
using std::endl;

int main()
{
  CBox myBox(4.0, 3.0, 2.0);
  CCandyBox myCandyBox;
  CCandyBox myMintBox(1.0, 2.0, 3.0, "Wafer Thin Mints");

  cout << endl
  << "myBox occupies " << sizeof myBox // Show how much memory
  << " bytes" << endl // the objects require
  << "myCandyBox occupies " << sizeof myCandyBox
  << " bytes" << endl
  << "myMintBox occupies " << sizeof myMintBox
  << " bytes";

  cout << endl
  << "myMintBox volume is " // Get volume of a
  << myMintBox.Volume(); // CCandyBox object
  cout << endl;
  return 0;
}
```

code snippet Ex9_03.cpp

# How It Works

As well as adding the additional constructor in the derived class, you have added an output statement in each constructor so you know when either gets called. The explicit call of the constructor for the CBox class appears after a colon in the function header of the derived class constructor. You have, perhaps, noticed that the notation is exactly the same as what you have been using for initializing members in a constructor, anyway:

```
// Calling the base class constructor
CCandyBox(double lv, double wv, double hv, char* strs = "Candy"):
CBox(lv, wv, hv)
{
...
}
```

This is perfectly consistent with what you are doing here, because you are essentially initializing a CBox sub-object of the derived class object. In the first case, you are explicitly calling the default constructor