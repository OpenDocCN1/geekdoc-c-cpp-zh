```
if ( temp = new char [ strlen (a) +1 ])
    strcpy ( temp, a );
else
    status = false;
return status; }
char* Knife::retrieveBladeType ( )
{ return bladeType; }
void Fork::updateNumberTynes (int x)
{ numberTynes = x; }
int Fork::retrieve numberTynes ( )
{ return numberTynes; }
```

In the calling program, after the Spoon object sp has been instantiated, the accessor methods for both the Flatware class and the Spoon class may be used to update the data members of that object as shown below.

```
sp.updateLength (6);
sp.updateMaterial ("silver");
sp.updateCapacity (3); // teaspoons
```

The updateLength and updateMaterial methods have been defined for the Flatware class. However, they are used immediately in the calling code above to update the Spoon object sp, which is also a Flatware object by Inheritance.

In the following example, we will use only the Flatware and Spoon classes to illustrate the use of Inheritance.

```
#include <iostream>
using namespace std;

class Flatware {
    protected: // Designate Base class data members as protected
    double length;
    char* material;
    public:
    Flatware ( ); // Default Constructor
    ~Flatware ( ); // Destructor
    void updateLength (double);
    double retrieveLength ( );
```