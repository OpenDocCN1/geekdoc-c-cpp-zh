# DATABASE AND ENTITY CLASSES

The sample database CourseManagement that is used with the transactions in this chapter is defined by the structure in Figure 25-2. The table Courses contains information about courses: course number and title. The table CourseDates contains the date of specific courses and is linked to the Courses table. The table Students contains information about persons attending a course. The table CourseAttendees is the link between Students and CourseDates. It defines which student is attending what course.

> NOTE You can download the database along with the source code for this chapter from the Wrox web site.

![](bbox=[0.1, 0.3, 0.68, 0.6])

FIGURE 25-2

The sample applications in this chapter use a library with entity and data access classes. The class Student contains properties to define a student—for example, FirstName, LastName, and Company (code file DataLib/Student.cs):

```
using System;
namespace Wrox.ProCSharp.Transactions
{
    [Serializable]
    public class Student
    {
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public string Company { get; set; }
        public int Id { get; set; }
        public override string ToString()
        {
```