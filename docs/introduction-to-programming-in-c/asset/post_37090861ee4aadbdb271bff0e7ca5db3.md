
The third item of syntax is the default constructor of the Base (Flatware) class. We observe that default constructors have been declared for all classes above, including the Base class and the three Dependent classes. In general, we should declare a default constructor for every class that we write, so that we know exactly the manner in which those objects that are declared without specific data-member values will be provided with values. In addition, the programmer's supplied default constructor in the Base class is used as the default by any constructor in one of the Dependent classes to declare values for the Base-class data members that are implicitly declared for objects of that Dependent class. When a default constructor is available in the Base class, an instantiation of an object of a Dependent class will use the default constructor of the Base class automatically. When an object of a Dependent class is declared, the declared constructor of its base class will be executed prior to its own constructor. We have to be aware of this execution sequence when planning the instantiation of objects of a Dependent class.

If the programmer does not declare a default constructor in the Base class and does not use the single-colon (:) operator to specify another constructor of the Base class, no constructor of the Base class will be used in the instantiation of an object of a Dependent class. However, the programmer may explicitly declare another Base-class constructor in the declaration of a constructor in the Dependent class by using the single-colon (:) operator. Specification of other constructors of the Base class when declaring a constructor of the Dependent class will be discussed below.

The fourth item of syntax is the destructor. You will notice that both the **Flatware** class and the **Knife** class have explicit destructors. The purpose of these destructors is to avoid memory leaks when objects of these classes are destructed. All objects of the **Flatware** class contain the **material** data member, which is intended to be a pointer-to-char in Heap memory, and likewise for all objects of the **Knife** class, which contain the **bladeType** data member. Both of these destructors use the **delete[]** operator to return Heap memory to the memory manager.

When the **Base** and **Dependent** classes have been declared for an Inheritance relationship, the application code can declare (instantiate) objects of any of these classes. Typically, objects of the **Base** class are not declared. Instead, objects of the **Dependent** classes are generally declared. For C++ interfaces, which we will discuss below in the section on Polymorphism. pointers to objects of the **Base** class are also declared.

Objects are subsequently declared in the application code. For example, a **Spoon** object may be declared as follows, using the default constructor of the **Spoon** class.

```
Spoon sp;
```

The instantiation of the **Spoon** object **sp** proceeds as follows. First, the object is provided with the two data members of a **Flatware** object—the **length** and a **material** pointer to a null-terminated character string. These two data members are initialized as shown by the default constructor for the **Flatware** class. The object’s **length** data member is initialized to 0, and its **material** data member is initialized with a pointer to a null string. Then, the object is provided with a **capacity** data member, which is initialized to a value of 1.

In order to update objects of the Spoon class, the accessor methods for both the Flatware class and the Spoon class would be implemented as shown below. As we can see, the two accessor methods of the Flatware class for length access the length data member directly. However, the method to update the material uses the new operator to access dynamic memory to acquire Heap memory for a string of characters. The method to retrieve the material simply returns a pointer to the string in dynamic memory, which contains the name of the material. In the third position, the accessor methods of the Spoon class access the capacity data member directly, as do the accessor methods for length of the Flatware class, as illustrated below.

```
void Flatware::updateLength (double a) { length = a; }
double Flatware::retrieveLength () { return length; }
bool Flatware::updateMaterial (char* a)
{ char* temp;
  bool status = true;
  if (temp = new char [ strlen (a) + 1 ])
  { strcpy ( temp, a );
    delete[] material;
    material = temp;
  }
  else
  status = false;
  return status; }
char* Flatware::retrieveMaterial ()
{ return material; }
```

The full method definitions for the accessor methods for the Fork and Knife classes can also be specified as follows.

```
void Knife::updateBladeType (char* a)
{ char* temp; bool status = true;
  if ( temp = new char [ strlen (a) + 1 ])
    strcpy ( temp, a );
  else
    status = false;
  return status; }
char* Knife::retrieveBladeType ( )
{ return bladeType; }
void Fork::updateNumberTynes (int x)
{ numberTynes = x; }
int Fork::retrieveNumberTynes ( )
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
    void updateMaterial (char*);
    char* retrieveMaterial ( );
};

class Spoon : public Flatware {
private:
    double capacity; // in multiples of teaspoons
public:
    Spoon ( ) { capacity = 1; } // i.e. one teaspoon
    void updateCapacity (double);
    double retrieveCapacity ( );
};

Flatware::Flatware ()
{ length = 0;
  material = new char [1];
  *material = '\0';
}
Flatware::~Flatware () // Destructor
{ delete [] material; }
void Flatware::updateLength (double a)
{ length = a; }
double Flatware::retrieveLength ( )
{ return length; }
void Flatware::updateMaterial (char* a)
{ char* temp;
  if (temp = new char [ strlen (a) + 1 ])
  { strcpy ( temp, a );
    delete[] material;
    material = temp;
  }
}
char* Flatware::retrieveMaterial ( )
{ return material; }
void Spoon::updateCapacity (double a)
{ capacity = a; }
double Spoon::retrieveCapacity ( )
{ return capacity; }
int main ( )
{
    Spoon sp;
    sp.updateLength (6);
    sp.updateMaterial ("silver");
    sp.updateCapacity (3); // teaspoons
    cout << "Spoon length is " << sp.retrieveLength()
         << ", material is " << sp.retrieveMaterial()
         << ", capacity is " << sp.retrieveCapacity()
         << endl;
    return 0;
}
```

The output from executing this program is as follows.

Spoon length is 6, material is silver, capacity is 3

## 18.1.2 Overload and Copy Constructors Under Inheritance

Overload and copy constructors can be defined for Base classes and their Dependent classes. When these types of constructors are declared for a Base class, they may be explicitly used in the declarations of all constructors of the Dependent classes.

For example, the following overload constructor may be defined for the Flatware class

```
Flatware (int, char*);
```

and its full method definition,

```
Flatware::Flatware (int len, char* matl) // Overload Constructor
{ length = len;
  material = new char [strlen(matl) + 1];
  if (material != NULL)
    strcpy (material, matl);
}
```

An overload constructor may also be defined for the Spoon class. If we wish to utilize the default constructor from the Flatware class, the overload constructor for the Spoon class would be specified implicitly in the definition of the default constructor for the Spoon class as follows.

```
Spoon (double);
```

And its full method definition would be
