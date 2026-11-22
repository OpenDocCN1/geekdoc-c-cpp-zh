
```cpp
class Customer : public Person
{
   private:
      double balanceDue;
   public:
      void setBalDue(double bal);
      void outputBalDue();
};
void Customer::setBalDue(double bal)
{
   balanceDue = bal;
}
void Customer::outputBalDue()
{
   cout << "ID #" << getId() << " Balance due $" <<
   balanceDue << endl;
}
```

Figure 10-8 (continued)

Besides being unable to directly access `private` members of a parent class, several parent class members are never inherited:

- constructors
- destructors
- friend functions
- overloaded new operators
- overloaded = operators

If a derived class requires any of the preceding items, the item must be explicitly defined within the derived class definition.

> Not only are friend functions not inherited, friendship also is not inherited.

### TWO TRUTHS AND A LIE: UNDERSTANDING INHERITANCE RESTRICTIONS

- 1. When a class serves as a base class to other classes, all of its members are included when you create an object from a derived class except for the private members.
- 2. Data and functions that are private can be accessed only within a class; protected data and functions can be accessed only by functions in the same class or by children classes; public data and functions can be accessed anywhere.
- 3. Constructors, destructors, friend functions, overloaded new operators, and overloaded = operators cannot be inherited.

The false statement is #1. Within a class, a derived class serves as a base class to other classes, all of its members are included when you create an object from a derived class except for the private members.

## CHOOSING THE CLASS ACCESS SPECIFIER

When you define a derived class, you can insert one of the three class access specifiers (public, private, or protected) just prior to the base class name. For example, you can write any of the following to indicate that a Customer is a Person:

```
class Customer : public Person
class Customer : protected Person
class Customer : private Person
```

C++ programmers usually use the public access specifier for inheritance. If a derived class uses the public access specifier for inheritance, then the following statements are true:

- » Base class members that are public remain public in the derived class.
- » Base class members that are protected remain protected in the derived class.
- » Base class members that are private are inaccessible in the derived class.

For example, if a Customer inherits publicly from Person, and Person contains a protected idNum field, then this field is also protected in the Customer class. That is, outside functions do not have access to it, but Customer class functions, and functions in classes that inherit from Customer, do have access to it.

If a derived class uses the protected access specifier for inheritance, then the following statements are true:

- » Base class members that are public become protected in the derived class.
- » Base class members that are protected remain protected in the derived class.
- » Base class members that are private are inaccessible in the derived class.

If a derived class uses the private access specifier for inheritance, then the following statements are true:

- » Base class members that are public become private in the derived class.
- » Base class members that are protected become private in the derived class.
- » Base class members that are private are inaccessible in the derived class.

No matter which access specifier you use when creating a derived class, access to parent class members remains more lenient than originally coded.

In other words, private base class members are always inaccessible in any classes derived from them. With private inheritance, both public and protected base class members become private. With protected inheritance, both public and protected base class members become protected. With public inheritance, both public and protected base class members retain their original access status. Table 10-4 summarizes this discussion.

| If inheritance access specifier is -> | private | protected | public |
| :--- | :--- | :--- | :--- |
| **If base class member is ↓** | | | |
| private | inaccessible | inaccessible | inaccessible |
| protected | private | protected | protected |
| public | private | protected | public |

Table 10-1 The effect of inheritance specifiers on derived class members

> » To phrase the relationship differently, if a class has private data members, they can be used only by member functions of that class. If a class has protected data members, they can be used by member functions of that class and by member functions of derived classes. If a class has public data members, they can be used by member functions of that class, by member functions of derived classes, and by any other functions, including the main() function of a program.

The important points to remember include:

> » A class's private data can be accessed only by a class's member functions (or friend functions), and not by any functions in derived classes. If a class serves as a base class, most often its data members are protected, or the data members are private and public functions are provided to retrieve the values.

> » The inheritance access specifier in derived classes is most often public, so that the derived class can refer to all nonprivate data and functions of the base class, and the nonprivate base class members retain their original accessibility level in the derived classes.

> » When a class is derived from another derived class, the newly derived class never has any more liberal access to a base class member than does its immediate predecessor.

### TWO TRUTHS AND A LIE: CHOOSING THE CLASS ACCESS SPECIFIER

- 1. If a derived class uses the public access specifier for inheritance, than base class members that are public remain public in the derived class, base class members that are protected remain protected in the derived class, and base class members that are private are inaccessible in the derived class.
- 2. A class's private data can be accessed only by a class's member functions and by functions in derived classes.
- 3. The inheritance access specifier in derived classes is most often public, so that the derived class can refer to all nonprivate data and functions of the base class, and the nonprivate base class members retain their original accessibility level in the derived classes.

## OVERRIDING INHERITED ACCESS

Nine inheritance access specifier combinations are possible: Base class members that are private, protected, or public can be inherited with private, protected, or public access. In addition, you can override the class access specifier for any specific class members.

You override the class access specifier when it does not suit your needs for some members of a class. For example, consider the InsurancePolicy base class in Figure 10-9. For illustration purposes, it contains data field members of each of the three types—one field, policyNumber, is private, another, policyHolder, is protected, and the third field, annualRate, is public. The setPolicy() and showPolicy() functions also are public.

```
class InsurancePolicy
{
   private:
      int policyNumber;
   protected:
      string policyHolder;
   public:
      double annualRate;
      void setPolicy(int, string, double);
      void showPolicy();
};
void InsurancePolicy::setPolicy(int num, string name,
   double rate)
{
   policyNumber = num;
   policyHolder = name;
   annualRate = rate;
}
void InsurancePolicy::showPolicy()
{
   cout << "Policy #" << policyNumber <<
      " Name: " << policyHolder <<
      " Annual premium : " << annualRate << endl;
}
```

Figure 10-9 The InsurancePolicy class

In the InsurancePolicy class in Figure 10-9, the showPolicy() function can refer to policyNumber, policyHolder, and annualRate. The function has access to all three data fields by virtue of being a member of the same class. Because the showPolicy() function is public, a main() function (or any other nonmember function) that uses the InsurancePolicy class can use showPolicy() to access any of the three data members.

Although it is unusual to make a class data member public, the field annualRate is public in the InsurancePolicy class. A main() function (or other nonmember function) can refer to annualRate directly, without using a class member function. For example, if you declare an InsurancePolicy object named aPolicy, as in Figure 10-10, then the statement cout << aPolicy.annualRate; works correctly.
