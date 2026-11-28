As another example of a situation in which the use of multiple inheritance might be appropriate, consider a professional sports organization that has various types of employees. Players and coaches are both employees, so the inheritance hierarchy shown in Figure H-2 is quite natural.

# Figure H-2

![](bbox=[0.335, 0.205, 0.65, 0.285])

Now consider an employee that is both a player and a coach. Such people have traditionally been called player-coaches. Because a player-coach is both a player and a coach, we get the inheritance diagram shown in Figure H-3.

# Figure H-3

![](bbox=[0.31, 0.415, 0.68, 0.56])

We will refer to the situation depicted in Figure H-3 as the multiple inheritance diamond. The upper part of the figure is the usual single inheritance structure because it shows that both Player and Coach have a single base class. The bottom part of the figure depicts multiple inheritance: it shows that PlayerCoach has two base classes.

# C++ Implementation of Multiple Inheritance

In C++, the inheritance hierarchy shown in the upper part of Figure H-3 might be implemented with code as follows:

# Contents of PlayerCoach.h

```
#include <string>
#include <iostream>
using namespace std;
class Employee
{
   string name;
public:
   string getName(){ return name; }
   Employee(string name){ this->name = name; }
};
```