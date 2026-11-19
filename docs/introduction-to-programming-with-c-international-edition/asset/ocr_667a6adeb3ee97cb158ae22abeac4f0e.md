![](bbox=[0.14, 0.07, 0.82, 0.22])

# FIGURE 13.4 The Student class describes student information.

Listing 13.15 defines the Student class in the header file, and Listing 13.16 implements the class. Note that the first name and last name are stored in two arrays of characters with a fixed-length 25 internally (lines 22, 24), so that every student record will have the same size. This is necessary to ensure that students can be read from the file correctly. Since it is easier to use the string type than C-string, the string type is used in the get and set functions for firstName and lastName (lines 12, 14, 16, 18).

# Listing 13.15 Student.h

```
#ifndef STUDENT_H
#define STUDENT_H
#include <string>
using namespace std;

class Student
{
public:
    Student();
    Student(const string& firstName, char mi,
            const string& lastName, int score);
    void setFirstName(const string& s);
    void setMi(char mi);
    void setLastName(const string& s);
    void setScore(int score);
    string getFirstName() const;
    char getMi() const;
    string getLastName() const;
    int getScore() const;

private:
    char firstName[25];
    char mi;
    char lastName[25];
    int score;
};
#endif
```