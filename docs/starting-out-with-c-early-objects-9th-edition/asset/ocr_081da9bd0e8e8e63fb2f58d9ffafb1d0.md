Recall from Chapter 11 that a derived class may override member functions that are defined in its base class. When a pointer to a base class is being used to access a member function that has been overridden by the derived class, the default C++ behavior is to use the version of the function that is defined in the class of the pointer rather than in the class of the object. For example, the code shared_ptr<Person> pP = make_shared<TFaculty>("Indiana Jones", Discipline::ARCHEOLOGY, "Dr."); sets pP, which is a pointer to the base class Person, to point to a TFaculty object. Note that TFaculty overrides the getName function defined in Person. In executing the statement cout << pP->getName(); the compiler is not aware that the actual class type of the object is TFaculty. The compiler sees the class type of the pointer and assumes that the class type of the object is the same as that of the pointer. Therefore, it calls the version of getName defined in the Person class. Program 15-1 illustrates these concepts.

# Program 15-1

```
// This program demonstrates type compatibility within
// an inheritance hierarchy.
#include "inheritance4.h"
#include <iostream>
using namespace std;

int main()
{
   shared_ptr<Person> pp;
   shared_ptr<Faculty> pf;
   shared_ptr<TFaculty> ptf;
   ptf = make_shared<TFaculty>("Indiana Jones",
      Discipline::ARCHEOLOGY, "Dr.");

   // Calling getName through a pointer to TFaculty uses
   // the version of getName in TFaculty
   cout << "Get name through a pointer to TFaculty: ";
   cout << ptf->getName() << endl;

   // Assignment of derived to base needs no cast
   pf = ptf;

   // Calling getName through a pointer to Faculty uses the
   // version of getName in Faculty
   cout << "Get name through a pointer to Faculty: ";
   cout << pf->getName() << endl;

   // Assignment of derived to base needs no cast
   pp = ptf;

   // Derived class members can be accessed using a cast
   cout << "Get name through a cast to pointer to TFaculty: ";
   cout << static_pointer_cast<TFaculty>(pp)->getName() << endl;
   (program continues)
```