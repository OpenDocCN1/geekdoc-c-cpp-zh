class is a special case of the base class, the set of objects that correspond to the derived class will be a *subset* of the set of objects that correspond to the base class. Thus, every object of the derived class is also an object of the base class. In other words, each derived class object is a base class object.

Class composition occurs whenever a class contains an object of another class as one of its member variables. Composition was discussed in Chapter 11, where it was pointed out that composition models a *has-a* relation between classes.

Because a derived class inherits all the members of its base class, a derived class effectively contains an object of its base class. Because of this, it is possible to use inheritance where a correct design would call for composition. As an example, consider a program that needs to represent data for a person, say the person's name and street address. The street address might consist of two lines:

+   123 Main Street
+   Hometown, 12345

Now suppose we had a class for representing a street address:

```
class StreetAddress
{
   private:
      string line1, line2;
   public:
      void setLine1(string);
      void setLine2(string);
      string getLine1();
      string getLine2();
};
```

Because a person's data has a name and a street address, the proper formulation of a class to represent a person's data would use composition in the following way:

```
class PersonData
{
   private:
      string name;
      StreetAddress address;
   public:
      ...
};
```

We have left off the rest of the class declaration for PersonData because we don't need it for our purposes.

It is possible to define this class using inheritance instead of composition. For example, we could define a class PersonData1 as follows:

```
class PersonData1:public StreetAddress
{
   private:
      string name;
   public:
      ...
};
```