![](bbox=[0.146, 0.133, 0.817, 0.326])

Listing 13.15 defines the Student class in the header file, and Listing 13.16 implements the class. Note that the first name and last name are stored in two arrays of characters with a fixed-length 25 internally (lines 22, 24), so that every student record will have the same size. This is necessary to ensure that students can be read from the file correctly. Since it is easier to use the string type than C-string, the string type is used in the get and set functions for firstName and lastName (lines 12, 14, 16, 18).

# Listing 13.15 Student.h

```
1 #ifndef STUDENT_H
2 #define STUDENT_H
3 #include <string>
4 using namespace std;
5
6 class Student
7 {
8 public:
9   Student();
10 Student(const string& firstName, char mi,
11   const string& lastName, int score);
12 void setFirstName(const string& s);
13 void setMI(char mi);
14 void setLastName(const string& s);
15 void setScore(int score);
16 string getFirstName() const;
17 char getMI() const;
18 string getLastName() const;
19 int getScore() const;
20
21 private:
22 char firstName[25];
23 char mi;
24 char lastName[25];
25 int score;
26 };
27
28 #endif
```