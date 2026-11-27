```
12 protected:
13 char name[NAME_SIZE]; // Student name
14 char idNumber[ID_SIZE]; // Student ID
15 int yearAdmitted; // Year student was admitted
16 public:
17 // Default constructor
18 Student()
19 {
20 name[0] = '\0';
21 idNumber[0] = '\0';
22 yearAdmitted = 0;
23 }
24 // Constructor
25 Student(const char *n, const char *id, int year)
26 { set(n, id, year); }
27 // The set function sets the attribute data.
28 void set(const char *n, const char *id, int year)
29 {
30 strcpy(name, n, NAME_SIZE); // Copy the name
31 name[NAME_SIZE - 1] = '\0'; // Place a null character
32 strcpy(idNumber, n, ID_SIZE); // Copy the ID number
33 idNumber[ID_SIZE - 1] = '\0'; // Place a null character
34 yearAdmitted = year; // Assign year admitted
35 }
36 // Accessor functions
37 const char *getName() const
38 { return name; }
39 const char *getIdNum() const
40 { return idNumber; }
41 int getYearAdmitted() const
42 { return yearAdmitted; }
43 // Pure virtual function
44 virtual int getRemainingHours() const = 0;
45 };
46 #endif
```

The Student class contains members for storing a student's name, ID number, and year admitted. It also has constructors and a mutator function for setting values in the name, idNumber, and yearAdmitted members. Accessor functions are provided that return the values in the name, idNumber, and yearAdmitted members. A pure virtual function named getRemainingHours is also declared.

The pure virtual function must be overridden in classes derived from the Student class. It was made a pure virtual function because this class is intended to be the base for classes that represent students of specific majors. For example, a CsStudent class might hold the data for a computer science student, and a BiologyStudent class might hold the data for a biology student. Computer science students must take courses in different disciplines than those taken by biology students. It stands to reason that the CsStudent class will calculate the number of hours taken in a different manner than the BiologyStudent class.

Let's look at an example of the CsStudent class.