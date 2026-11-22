In plain English, this means that if fields in your table are not entirely related to a primary key, you have more work to do. In the students-and-courses example, you need to break out the courses into their own table and modify the students_courses table.

CourseID, CourseDescription, and CourseInstructor can become a table called courses with a primary key of CourseID. The students_courses table should then just contain two fields: StudentID and CourseID. You can see this new design in Figure 16.10.

![](bbox=[0.09, 0.27, 0.75, 0.39])

FIGURE 16.10 Taking your tables to second normal form.

This structure should look familiar to you as a many-to-many relationship using an intermediary mapping table. The third normal form is the last form we look at here, and you should find that it is just as simple to understand as the first two.

# Third Normal Form

The rule for the third normal form is as follows:

+   - No attributes depend on other nonkey attributes.

This rule simply means that you need to look at your tables and see whether you have more fields that can be broken down further and that are not dependent on a key. Think about removing repeated data and you'll find your answer: instructors. Invariably, an instructor teaches more than one class. However, CourseInstructor is not a key of any sort. So, if you break out this information and create a separate table purely for the sake of efficiency and maintenance (as shown in Figure 16.11), that is the third normal form.

Third normal form is usually adequate for removing redundancy and allowing for flexibility and growth.

The next section gives you some pointers for the thought process involved in database design and where it fits in the overall design process of your application.