# EXAMPLE 6.2 src/derivation/qmono/student.cpp

```
[ . . . ]
#include <QTextStream>
#include "student.h"
Student::Student(QString nn, long id, QString major, int year)
  : m_Name(nn), m_Major(major), m_StudentId(id), m_Year(year) {}
QString Student::getClassName() const {
  return "Student";
}
QString Student::toString() const {
  QString retval;
  QTextStream os(&retval);
  os << "[" << os.getClassName() << "]"
     << " name: " << m_Name
     << " id: " << m_StudentId
     << " year: " << m_yearStr()
     << " Major: " << m_Major ;
  return retval;
}
```

1 Write to the stream and return its string.

The Undergrad member functions are defined in Example 6.3. It is clear that Undergrad::toString() must produce a string that contains the Student data in addition to its own data m_SAT (the combined Scholastic Aptitude Test score).2 Keeping in mind that the data members of Student are private, the solution to this problem is for Undergrad::toString() to call the public function, Student::toString(). Thus, encapsulation is preserved and responsibility is properly distributed: Student takes care of Student data and Undergrad takes care of Undergrad data.