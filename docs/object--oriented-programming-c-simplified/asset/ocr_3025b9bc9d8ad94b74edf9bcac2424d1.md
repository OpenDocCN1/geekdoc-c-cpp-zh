```
}
getch( );
}
```

# OUTPUT :

Color of spinach is green
Spinach grows above ground
Color of Potato is white
Potato grows under ground
Color of Onion is red
Onion grows under ground
Color of Tomato is red
Tomato grows above ground

# EXPLANATION :

The class vegetable declares two pure virtual functions. The function color is for finding the color of the vegetable and wh_grow for finding where the vegetable grows underground or above ground. Any class which inherits the Vegetable class has to redefined these functions and tell what the color of vegetable is and where it grows. This class Vegetable is inherited by 4 different classes viz Spinach, Potato, Onion and Tomato. Each class does provide implementation of both the functions. In the main we create an array of pointer of ptr of class Vegetable type. In each location of this array we assign dynamically created objects of various derived classes as shown :

```
ptr[0]=new Spinach;
ptr[1]=new Potato;
ptr[2]=new Onion;
ptr[3]=new Tomato;
```

```
/*PROG 10.25 CHECKING WHETHER SWEET CONTAINS MAWA AS ITS MAIN INGREDIENT */

#include <iostream.h>
#include <conio.h>

class Sweet
{
public :
virtual void mawastatus( ) =0;
};
class Burfi :public Sweet
{
public :
void mawastatus( )
{

```