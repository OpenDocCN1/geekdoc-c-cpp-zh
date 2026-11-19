# EXAMPLE 2.28 src/statics/static3.cpp

```
#include "static3.h"
#include <iostream>
int Client::s_AveID(1000);
int main() {
Client cust1("George");
cout << cust1.getID() << endl;
cout << Client::getName() << endl;
}
```

# 8. Design and implement a Date class based on Figure 2.8, subject to the following restrictions and suggestions.

![](bbox=[0.35, 0.39, 0.63, 0.58])

FIGURE 2.8 Date UML Class Diagram

+   - Each Date must be stored as a single integer equal to the number of days since the fixed base date, January 1, 1000 (or some other date if you prefer). Call that data member m_DaysSinceBaseDate.
+   - The base year should be stored as a static int data member (e.g., 1000 or 1900).
+   - The class has a constructor and a set function that have year, month, day parameters. These three values must be used to compute the number of days from the base date to the given date. We have specified a private member function named ymd2dsbd() to do that calculation for both.
+   - The toString() function returns a representation of the stored date in some standard string format that is suitable for display (e.g., yyyy/mm/dd).