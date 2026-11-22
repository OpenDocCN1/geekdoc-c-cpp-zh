major flaw of this generation language is that reliability of the system is affected and the overall clarity of the solution is lost because the subprogram have strong intracoupling.

During the late second generation, languages that support parameter passing were invented and the concept of control structure, the concept of scope of declaration of variable evolved which give rise to another type of abstraction known as procedure abstraction which permits the programmer to write much more complex program. The topology of late second and early third generation languages is shown in Fig. 1.2.

![](bbox=[0.25, 0.18, 0.75, 0.3])

# 1.2.3 Third Generation Languages

During this period, the cost of computer hardware was reduced drastically, but the computing capability was increased exponentially and, hence, the problem domain of the computers was widened. Programming languages of this generation were capable of handling much larger problems. Here also the primary focus was on function abstraction. These languages are also known as procedure-oriented languages, e.g., C, Pascal, etc.

Here the given problem is decomposed into a number of subtasks. Each of these subtasks can be solved with the help of function written for that purpose. A program in a procedure-oriented language is nothing but a set of functions. Each function has a well-defined purpose and a well-defined interface to other functions. A function can have its own data known as local data and multiple functions can access the same data known as global data. This approach of dividing a large program into a number of smaller and simpler functions is known as structured programming. Structured programming approach is capable of handling the complexity to some extent which permits building different parts of the same program independently. Different modules of the program can be separately compiled.

Structured programming technique was a widely used programming technique till the advent of object-oriented approach. The ability of the structured programming to handle the large complex program deteriorates as the size and the complexity of the program increase beyond certain limits. Some of the major drawbacks of procedure-oriented languages are:

+   1. Since every function has the access to global data, it is difficult to keep track of changes to global data in a large program. Global data is not fully secured in a procedure-oriented language.
+   2. Whenever a global data is altered, it is necessary to modify all the functions that access that data and, hence, program modification was programmer's nightmare.
+   3. They do not model real-world problems efficiently. There is no one-to-one correspondence between problem elements and functions. Not every problem element can be written as a function because functions are action-oriented.
+   4. Limited support for data abstraction and the error detection was possible only during execution which is not preferred for developing complex program.

Some of the characteristics of procedure-oriented languages are:

+   1. Importance is on algorithms rather than data.