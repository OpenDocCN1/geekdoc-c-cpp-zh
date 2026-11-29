StudentCourse table! Why are those records deleted and who did it? To answer this question, we need to review the building process of our sample Oracle database. Recall that when we built our sample database in Chapter 2, we set up the relationships between four tables by using the foreign and the primary keys. Now let's take a closer look at those elements to try and answer this question in the next section.

# 8.9.2.4 Constraint Property—On Delete Cascade in Data Table

Recall that in Section 2.11.3 in Chapter 2, we used the constraint property to set up foreign keys and create relationships between tables. When we add a foreign key to a table, we need to indicate the Constraint Name and the Constraint Type. For example, to create a foreign key for the StudentCourse table and set up a relationship between the Course and the StudentCourse table, we selected the course_id as the primary key for the Course table and used it as a foreign key for the StudentCourse table. To create this foreign key to the StudentCourse table, the Constraint Name and the Constraint Type are:

+   * STUDENTCOURSE_COURSE_FK
+   * Foreign Key

The important point is that there is a checkbox named On Delete Cascade, which is located at the right of the Constraint Type textbox. We checked this checkbox when we created this foreign key for the StudentCourse table. To make this issue clear, we redisplay Figure 2.65 in Chapter 2, as Figure 8.76 in this section.

![](bbox=[0.1, 0.55, 0.81, 0.92])

Figure 8.76 Create the foreign key between the StudentCourse and the Course table.