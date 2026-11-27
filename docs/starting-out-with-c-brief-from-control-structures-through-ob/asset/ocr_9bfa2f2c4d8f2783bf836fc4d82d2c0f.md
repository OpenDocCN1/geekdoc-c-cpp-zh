```
class BaseClass
{
   public:
      void showMessage()
      { cout << "This is the Base class.\n"; }
};

class DerivedClass : public BaseClass
{
   public:
      void showMessage()
      { cout << "This is the Derived class.\n"; }
};

int main()
{
   BaseClass b;
   DerivedClass d;

   b.showMessage();
   d.showMessage();

   return 0;
}
```

**Program Output**
This is the Base class.
This is the Derived class.

In Program 15-7, a class named BaseClass is declared with a member function named showMessage. A class named derivedClass is then declared, also with a showMessage member function. As their names imply, DerivedClass is derived from BaseClass. Two objects, b and d, are defined in function main. The object b is a BaseClass object and d is a DerivedClass object. When b is used to call the showMessage function, it is the BaseClass version that is executed. Likewise, when d is used to call showMessage, the DerivedClass version is used.

# 15.5 Class Hierarchies

**CONCEPT:** A base class can also be derived from another class.

Sometimes it is desirable to establish a hierarchy of classes in which one class inherits from a second class, which in turn inherits from a third class, as illustrated by Figure 15-4. In some cases, the inheritance of classes goes on for many layers.

In Figure 15-4, ClassC inherits ClassB's members, including the ones that ClassB inherited from ClassA. Let's look at an example of such a chain of inheritance. Consider the following PassFailActivity class, which inherits from the GradedActivity class. The