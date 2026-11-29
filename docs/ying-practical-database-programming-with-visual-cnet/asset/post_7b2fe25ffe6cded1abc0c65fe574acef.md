
Open this Web method and perform the modifications shown in Figure 9.125 to this Web method.

Let's take a closer look at these modifications to see how they work.

- A. Change the name of this Web method from GetSQLInsertCourse to GetOracleInsertCourse. Also change the name of the returned base class from SQLInsertBase to OracleInsertBase.
- B. Change the name of the Package that we will develop in the next section from dbo.WebSelectCourseSP to WebSelectCourseSP.SelectCourse. The prefix WebSelectCourseSP is a Package and the SelectCourse is a stored procedure.
- C. Change the prefix from Sql to Oracle for all data classes and from sql1 to ora1 for all data objects used in this method. Also change the name of the return instance from GetSQLResult to GetOracleResult. Change the first member data from SQLInsertOK to OracleInsertOK.

![](img/11be9e4dde15044cb2e8250d8afd8922_890_0.png)

Figure 9.125 Modified Web method GetOracleInsertCourse.

- D. Add two OracleParameter objects paramCourseID and paramCourseInfo. Because of some differences between the SQL Server and Oracle databases, we need to use the different ways to assign parameters to the Command object later.

- E. Change the name of the method from SQLConn to OracleConn. Change the second member data from SQLInsertError to OracleInsertError.

- F. Initialize two OracleParameter objects by assigning them with the appropriate values. Note the second parameter paramCourseInfo. The data type of this parameter is Cursor and the Direction is Output. Both values are very important to this parameter and must be assigned exactly as we did here. Otherwise a running exception will be encountered when the project runs.

- G. Add two statements to add two OracleParameter objects to the Command object.

- H. Change the names of two passed arguments to the method FillCourseDetail() from GetSQLResult to GetOracleResult and from sqlReader to oraReader.

- I. Change the name of the returned instance from GetSQLResult to GetOracleResult and change the second member data from SQLInsertResult to OracleInsertError.

Your modified Web method GetOracleInsertCourse() should match that shown in Figure 9.125. All modified parts have been highlighted in bold.

The modifications to the related method FillCourseDetail() are simple, and the only modifications are to change the data type of two passed arguments sResult and sReader. Change the data type of the first argument from SQLInsertBase to OracleInsertBase, and change the data type for the second argument from SqlDataReader to OracleDataReader.

Now let's create an Oracle Package WebSelectCourseSP that contains a stored procedure SelectCourse to perform this course detailed information query. In this section we use the Object Browser page in Oracle Database 10g XE to build this Package.

Open the Oracle Database 10g XE home page by going to Start|All Programs|Oracle Database 10g Express Edition|Go To Database Home Page items. Enter correct username and password such as CSE_DEPT and rebake to complete the login process. Then click on the Object Browser and select Create|Package item to open the Create Package window.

Each package has two parts: the definition or specification part and the body part. First, let's create the specification part by checking the Specification radio button and click on the Next button to open the Name page, which is shown in Figure 9.126. Enter the package name WebSelectCourseSP into the Package Name box and click on the Next button to go to the specification page.

A default package specification prototype, which includes a procedure and a function, is provided in this page, and you need to use your real specifications to replace those default items. Since we don't need any function in our application, remove the default function prototype, and change the default procedure name from the test to our procedure name SelectCourse. Your finished codes for the specification page should match that shown in Figure 9.127.

In line 2, we defined the returned data type as a CURSOR_TYPE by using:

```
TYPE CURSOR_TYPE IS REF CURSOR;
```

since we must use a cursor to return a group of data and the IS operator is equivalent to an equal operator.

![](img/11be9e4dde15044cb2e8250d8afd8922_892_0.png)

Figure 9.126 Name page of the Package window.

![](img/11be9e4dde15044cb2e8250d8afd8922_892_1.png)

Figure 9.127 Coding for the Specification page.

The prototype of the procedure SelectCourse() is declared in line 3. Two arguments are used for this procedure: the input parameter CourseID, which is indicated as an input by using the keyword in followed by the data type of VARCHAR2. The output parameter is a cursor named CourseInfo followed by a keyword out. Each PL-SQL statement must end in a semicolon, and this rule is also applied to the end statement. Next we need to create the body block of this package. Click on the Finish button to complete the specification setup step. Click the Body tab to open the Body page, which is shown in Figure 9.128. Click on the Edit button to begin to create our body part. Enter the PL-SQL codes into this body, which are shown in Figure 9.129. The procedure prototype is redeclared in line 2. Starting from begin, our real SQL statements are included in lines 6 and 7. The OPEN CourseInfo FOR command is used to assign the returned course data columns from the following query to the cursor variable CourseInfo. Recall that we used a SET command to perform this assignment in the SQL Server stored procedure in Section 5.19.2.7.4 in Chapter 5. There are two end commands applied at the end of this Package. The first one is used to end the stored procedure and the second one is for the Package.

Now let's compile our package by clicking on the Compile button. A successful compiling information PL/SQL code successfully compiled (11:27:33) is displayed if this package is bug free, which is shown in Figure 9.130.

![](img/11be9e4dde15044cb2e8250d8afd8922_893_0.png)

Figure 9.128 Opened Body page of the package.

![](img/11be9e4dde15044cb2e8250d8afd8922_893_1.png)

Figure 9.129 Codes for the Body part of the package.

![](img/11be9e4dde15044cb2e8250d8afd8922_894_0.png)

Figure 9.130 Compiled coding for the body part of the package.

At this point, we finished the development of our Oracle package and all modifications to our new Web Service project. Close the Oracle Database 10g XE by clicking on the Close button located at the upper-right corner of the window.

Now let's run our Web Service project to test the data insertion function. Click the Start Debugging button to run our Web Service.

First, let's test the Web method SetOracleInsertSP() by clicking on this method. Enter the input parameters shown in Figure 9.131 into the associated Value boxes in the opened parameter-input page, and click on the Invoke button to run this method. The running result of this Web method is shown in Figure 9.132.

It can be found that the running result of this Web method is fine, and this can be confirmed by the returned status variable <OracleInsertOK> whose value is true. Another way to confirm this data insertion is to open our sample database CSE_DEPT from the Oracle Database 10g XE and open the Course table using the Browser Object to check this new inserted course. An example of our opened course table is shown in Figure 9.133, and you can find that the new inserted course CSE-575 is located in the last row in this Course table.

Now let's test the second Web method GetOracleInsert(). Close the current running result page by clicking on the Close button located at the upper-right corner of that page, and click on the Back button from the SetOracleInsertSP page to return to the initial default Web interface. Click on the Web method GetOracleInsert to open its parameter-input page. On the opened parameter-input page, enter the faculty name Ying Bai into the Value box and click on the Invoke button to run this method. The running result is shown in Figure 9.134.
