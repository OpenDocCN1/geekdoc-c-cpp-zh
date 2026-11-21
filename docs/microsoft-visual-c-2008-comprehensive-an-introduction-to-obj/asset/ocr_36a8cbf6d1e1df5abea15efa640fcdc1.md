![](bbox=[0.196, 0.106, 0.597, 0.246])

Figure 7-46 Output of CreateStudents2 program

# CREATING AN ARRAY OF OBJECTS

Just like variables of the built-in, primitive data types, objects you create can be stored in arrays. In the next steps, you will create an array of Student objects. You will prompt the user for data to fill the array, and you will sort the array by student ID number before displaying all the data.

# To create and use an array of objects:

+   1. Open the CreateStudents2.cs file and immediately save it as CreateStudents3.cs. Change the class name to CreateStudents3.
+   
+   2. Delete all the existing statements in the Main() method, leaving the opening and closing curly braces. Between the braces, declare an array of eight Student objects. Also declare a variable to use as an array subscript and declare three variables that will temporarily hold a user's input data before Student objects are constructed.
+      Student[] student = new Student[8];
+      int x;
+      int id;
+      string name;
+      double gpa;
+   
+   3. In a loop, call a GetData() method (which you will write shortly); send it out arguments so that you can retrieve values for variables that will hold an ID number, name, and grade point average. Then, in turn, send these three values to the Student constructor for each of the eight Student objects.
+      for (x = 0; x < student.Length; ++x)
+      {
+      GetData(out id, out name, out gpa);
+      student[x] = new Student(id, name, gpa);
+      }
+   
+   4. Call the Array.Sort() method, sending it the student array. Then, one object at a time in a loop, call the Display() method that you wrote in a previous set of steps.
+      Array.Sort(student);
+      Console.WriteLine("Sorted List:");
+      for (x = 0; x < student.Length; ++x)
+      Display(student[x]);