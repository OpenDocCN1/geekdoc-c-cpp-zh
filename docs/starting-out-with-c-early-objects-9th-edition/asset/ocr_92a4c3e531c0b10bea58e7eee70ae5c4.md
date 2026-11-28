# Superclasses and Subclasses

We can think of a class as describing the set of all objects that have certain characteristics. An object of a derived class inherits all the characteristics of the base class, so it can be regarded as belonging to the base class. Thus, objects of the derived class are just specialized objects of the base class. For this reason, the derived class is often called a subclass of the base class, and the base class is called a superclass of the derived class.

# Multiple Inheritance

C++ supports multiple inheritance in which a derived class simultaneously derives from two or more base classes. Though interesting, multiple inheritance can lead to programs that are very difficult to understand and is rarely useful in practice. You can find a discussion of it in Appendix H on the book's companion website.

Appendix F on the book's companion website shows how to represent inheritance using UML.

# 11.13 Protected Members and Class Access

CONCEPT: Protected members of a base class are like private members, except they may be accessed by derived classes. The base class access specification determines how private, protected, and public base class members are accessed when they are inherited by the derived class.

Until now you have used two access specifications within a class: private and public. C++ provides a third access specification, protected. Protected members of a base class are like private members, except they may be accessed by member functions of a derived class. Protected members are inaccessible to all other code in the program.*

Let us suppose we want to add to the Faculty class a constructor that takes as parameter the name and department of a professor. The best way to accomplish this is to have the constructor call the setName() member function inherited from the Person class. To illustrate the use of protected members, however, we will change the access specification of the name field of the Person class to protected and have the Faculty constructor access it directly. We make similar changes to the Student class, adding a constructor that takes parameters and sets the protected member name. The resulting code is stored in the inheritance1.h file:

```
Contents of Inheritance1.h
1 #include <string>
2 #include <memory>
3 using namespace std;
4
5 enum class Discipline {ARCHEOLOGY, BIOLOGY, COMPUTER_SCIENCE};
6 enum class Classification {FRESHMAN, SOPHOMORE, JUNIOR, SENIOR};
7
```

*Friend functions and friend classes have access to both private and protected members