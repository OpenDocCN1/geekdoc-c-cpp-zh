To add overloaded constructors to the Student class:

+   1. Open the file that contains the Student class if it is not still open on your screen. Just before the closing curly brace for the Student class, add the following constructor. It takes three parameters and assigns them to the appropriate fields:
+   
+   ```csharp
+   public Student(int id, string name, double gpa)
+   {
+       IdNumber = id;
+       LastName = name;
+       GradePointAverage = gpa;
+   }
+   ```

+   2. Add a second parameterless constructor. It calls the first constructor, passing 0 for the ID number, “XXX” for the name, and 0.0 for the grade point average. Its body is empty.
+   
+   ```csharp
+   public Student() : this(0, “XXX”, 0.0)
+   {
+   }
+   ```

+   3. Change the name of the CreateStudents class to CreateStudents2.

+   4. After the existing declarations of the Student objects, add two more declarations. With one, use three arguments, but with the other, do not use any.
+   
+   ```csharp
+   Student third = new Student(456, “Marco”, 2.4);
+   Student fourth = new Student();
+   ```

+   5. At the end of the Main() method, just after the two existing calls to the Display() method, add two more calls using the new objects:
+   
+   ```csharp
+   Display(third);
+   Display(fourth);
+   ```

+   6. Save the file, then compile and execute it. The output looks like Figure 9-46. All four objects are displayed. The first two have had values assigned to them after declaration, but the third and fourth ones obtained their values from their constructors.