10. An operator may be ______ to work with a specific class.

11. When the ______ operator is overloaded, its function must have a dummy parameter.

12. Making an instance of one class a member of another class is called ______.

13. Object composition is useful for creating a(n) ______ relationship between two classes.

14. A constructor that takes a single parameter of a type different from the class type is a ______ constructor.

15. The class Stuff has both a copy constructor and an overloaded = operator. Assume that blob and clump are both instances of the Stuff class. For each of the statements, indicate whether the copy constructor or the overloaded = operator will be called.

```
Stuff blob = clump;
clump = blob;
blob.operator=(clump);
showValues(blob); // Blob is passed by value.
```

16. Explain the programming steps necessary to make a class's member variable static.

17. Explain the programming steps necessary to make a class's member function static.

18. Consider the following class declaration:

```
class Thing
{
   private:
      int x;
      int y;
      static int z;
   public:
      Thing()
      { x = y = z; }
      static void putThing(int a)
      { z = a; }
};
int Thing::z = 0;
```

Assume a program containing the class declaration defines three Thing objects with the following statement:

```
Thing one, two, three;
```

+   A) How many separate instances of the x member exist?
+   B) How many separate instances of the y member exist?
+   C) How many separate instances of the z member exist?
+   D) What value will be stored in the x and y members of each object?
+   E) Write a statement that will call the putThing member function before the Thing objects are defined.

19. Describe the difference between making a class a member of another class (object composition) and making a class a friend of another class.

20. What is the purpose of a forward declaration of a class?