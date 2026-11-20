```
// If the before-increment time is
// 23:45:53, the time is reset to 00:45:53.
bool equalTime(const clockType& otherClock) const;
//Function to compare the two times.
//Postcondition: Returns true if this time is equal to
//otherClock; otherwise, returns false.
```

```
clockType(int hours, int minutes, int seconds);
//Constructor with parameters.
//The time is set according to the parameters.
//Postcondition: hr = hours; min = minutes;
//sec = seconds;
//The constructor checks whether the
//values of hours, minutes, and seconds
//are valid. If a value is invalid,
//the default value 0 is assigned.
```

```
clockType();
//Default constructor
//The time is set to 00:00:00.
//Postcondition: hr = 0; min = 0; sec = 0;
```

```
private:
int hr; //variable to store the hours
int min; //variable to store the minutes
int sec; //variable to store the seconds
};
```

```
//clockTypeImp.cpp, the implementation file
```

```
#include <iostream>
#include "clockType.h"
using namespace std;
```

```
//Place the definitions of the member functions of the class
//clockType here.
```

Next, we describe the user file containing the program that uses the class clockType.

```
//The user program that uses the class clockType
#include <iostream>
#include "clockType.h"
```