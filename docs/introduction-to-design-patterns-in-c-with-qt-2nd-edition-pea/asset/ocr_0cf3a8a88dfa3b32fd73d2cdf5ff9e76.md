# 6.1.2 Exercises: Simple Derivation

+   1. Build and run the Student application described in Section 6.1 and Section 6.1.1. Then remove the base class initializer from the Undergrad constructor. Describe and explain what happens when you try to build the application.

+   2. Modify the client code so that it uses message boxes for output instead of standard out.

+   3. Modify the application so that the finish() function checks the year of any Undergrad student and gives a more appropriate message. For example, it does not make sense for a Freshman, Sophomore, or Junior to apply for graduation. How should GradStudents be handled?

# 6.2 Derivation with Polymorphism

We now introduce another powerful feature of object-oriented programming: polymorphism. Example 6.6 differs from the previous example in only one important way: the use of the keyword virtual in the base class definition.

# EXAMPLE 6.6 src/derivation/qpoly/student.h

```
[ ... ]
class Student {
public:
    Student(QString nn, long id, QString major, int year = 1);
    virtual ~Student() {}
    virtual QString getClassName() const;
    QString toString() const;

private:
    QString m_Name;
    QString m_Major;
    long m_StudentId;

protected:
    int m_Year;
    QString yearStr() const;
};
```

+   1 We added the keyword virtual here.
+   2 We added virtual here also.
+   3 This should also be virtual.