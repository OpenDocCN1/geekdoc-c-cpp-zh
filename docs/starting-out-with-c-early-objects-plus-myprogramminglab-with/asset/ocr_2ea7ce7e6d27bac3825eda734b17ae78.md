```
31 };
32
33 class Faculty:public Person
34 {
35 private:
36 Discipline department;
37 public:
38 // Constructor
39 Faculty(string fname, Discipline d) : Person(fname)
40 {
41 department = d;
42 }
43
44 void setDepartment(Discipline d) { department = d; }
45 Discipline getDepartment() const { return department; }
46 };
```

# Contents of inheritance2.cpp

```
1 #include "inheritance2.h"
2 //********************************************************
3 // Constructor for the Student class. *
4 //********************************************************
5 Student::Student(string sname, Discipline d, Person *adv)
6 : Person(sname) // Base constructor initialization
7 {
8 major = d;
9 advisor = adv;
10 }
```

The new constructors are demonstrated in Program 11-21App on the book’s companion website, which is virtually the same as Program 11-19. The only difference is that Program 11-21App includes inheritance2.h rather than inheritance1.h, and must be compiled and linked with inheritance2.cpp. It can be found in the file Pr11-21App.cpp on the book’s companion website.

It is important to remember that the arguments to the base class constructor must be specified in the definition of the derived class constructor, and not in its declaration. In the case of the Student class, the declaration of the constructor occurs at line 25 of the inheritance.h file. The corresponding definition starts at line 5 of the inheritance.cpp file, and specifies the argument to pass to the Person superclass in line 6.

![](bbox=[0.122, 0.742, 0.162, 0.782])

# Checkpoint

+   11.42 What is the reason that base class constructors are called before derived class constructors?
+   
+   11.43 Why do you think the arguments to a base class constructor are specified in the definition of the derived class constructor rather than in the declaration?
+   
+   11.44 Passing arguments to base classes constructors solves the problem of selecting a base class constructor in inheritance. Can the same problem arise with composition? That is, might there be a case where a constructor of a class might have to pass arguments to the constructor of a contained class? If so, guess the