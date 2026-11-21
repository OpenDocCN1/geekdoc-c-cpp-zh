A common problem with multiple inheritance is that each of the base classes might contain data members or member functions that have the same name. This can lead to ambiguity problems when you attempt to compile. Consider the multiple-inheritance example (Figs. 23.7–23.11). Class Base1 (Fig. 23.7) contains one protected int data member—value (line 20), a constructor (lines 10–13) that sets value and public member function getData (lines 15–18) that returns value.

```
// Fig. 23.7: Base1.h
// Definition of class Base1
#ifndef BASE1_H
#define BASE1_H

// class Base1 definition
class Base1
{
public:
   Base1( int parameterValue )
      : value( parameterValue )
   { } // end Base1 constructor

   int getData() const
   {
      return value;
   } // end function getData

protected:
   int value; // inherited by derived class
}; // end class Base1

#endif // BASE1_H
```

# Fig. 23.7 | Demonstrating multiple inheritance—Base1.h.

Class Base2 (Fig. 23.8) is similar to class Base1, except that its protected data is a char named letter (line 20). Like class Base1, Base2 has a public member function getData, but this function returns the value of char data member letter.

```
// Fig. 23.8: Base2.h
// Definition of class Base2
#ifndef BASE2_H
#define BASE2_H

// class Base2 definition
class Base2
{
public:
   Base2( char characterData )
      : Letter( characterData )
   { } // end Base2 constructor
```

# Fig. 23.8 | Demonstrating multiple inheritance—Base2.h. (Part 1 of 2)