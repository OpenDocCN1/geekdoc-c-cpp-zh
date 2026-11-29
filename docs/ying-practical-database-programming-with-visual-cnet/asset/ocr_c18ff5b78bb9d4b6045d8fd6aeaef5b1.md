![](bbox=[0.08, 0.1, 0.84, 0.46])

Figure 9.46 Running result of the first Web method.

# 9.4.3.2 Develop Second Web Method GetSQLInsert

The function of this Web method is to retrieve all course_id, which includes the original and the new inserted course_id, from the Course table based on the input faculty name. This Web method will be called or consumed by a client project later to get back and display all course_id in a listbox control in the client project.

Recall that in Section 5.19.2 in Chapter 5, we developed a joined-table query to perform the data query from the Course table to get all course_id based on the faculty name. The reason for that is because there is no faculty name column available in the Course table, and each course or course_id is related to a faculty_id in the Course table. In order to get the faculty_id that is associated with the selected faculty name, one must first go to the Faculty table to perform a query to obtain it. In this situation, a join query is a desired method to complete this function.

We will use the same strategy to perform this data query in this section. Open the code window of our code-behind page WebServiceSQLInsert.cs and enter the codes shown in Figure 9.47 into this page to create our new Web method GetSQLInsert().

Let's take a closer look at the codes in this Web method to see how they work.

+   A. The returning data type for this Web method is our modified base class SQLInsertBase, and all course information is stored in the different member data in this class. The input parameter to this Web method is a selected faculty name.

+   B. The joined-table query string is defined here, and an ANSI92 standard, which is an up-to-date standard, is used for the syntax of this query string. The ANSI 891, which is an out-of-date syntax standard, can still be used for this query string definition. However, the