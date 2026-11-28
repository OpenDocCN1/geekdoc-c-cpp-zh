In Tutorial 10-3, you complete an application that uses an abstract base class with an abstract property.

# Tutorial 10-3: Completing the Computer Science Student Application

VideoNote Tutorial 10-3: Completing the Computer Science Student Application

In this tutorial, you will write an abstract class named `Student`. The `Student` class holds data that is common to all students, but it does not hold all the data needed for students of specific majors. The `Student` class is intended to be a base class that can be derived by other classes that represent students of specific majors.

The `Student` class has a Name property to hold a student's name and an ID property to hold a student's ID number. It also has an abstract read-only property named RequiredHours. The purpose of the RequiredHours property is to hold the number of required hours for a specific major. Any class that is derived from the `Student` class must override the RequiredHours property.

You also write a class named `CompSciStudent`, which is derived from the Student class. The `CompSciStudent` class has a field named `AcademicTrack`, which holds the name of the student's academic track. It also overrides the RequiredHours property to calculate and return the number of hours required for a computer science major.

You will demonstrate the classes in the Computer Science Student application. The application's form, which has already been created for you, is shown in Figure 10-10. When you run the completed application, you will enter a student's name and ID number into the text boxes, and you will select an academic track using the radio buttons. When you click the Get Required Hours button, the application will create a `CompSciStudent` object, initialized with the data you entered. It will then get the value of the RequiredHours property and display it on the form.

# Figure 10-10 The Computer Science Student application's form

![](bbox=[0.305, 0.59, 0.555, 0.8])

+   Step 1: Start Visual Studio. Open the project named Computer Science Student in the Chap10 folder of the Student Sample programs.

+   Step 2: Click Project on the Visual Studio menu bar and then select Add Class... The Add New Item window should appear. Make sure Class is selected as the type of item. Change the default filename to Student.cs and then click the Add button. This adds a source code file named Student.cs to the project.