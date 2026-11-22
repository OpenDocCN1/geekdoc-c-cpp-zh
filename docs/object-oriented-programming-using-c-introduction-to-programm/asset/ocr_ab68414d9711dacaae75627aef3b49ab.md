+   20. Which statement is true in C++?
+   a. A child class can have multiple parents.
+   b. A parent class can have multiple children.
+   c. Both of the above are true.
+   d. None of the above is true.

# EXERCISES

+   1. Complete the following tasks:
+   a. Create a base class named `Rectangle` that includes data members for the length and width of a `Rectangle`, as well as functions to assign and display those values. Derive a class named `Block` that contains an additional data member to store height, and contains functions to assign and display the height. Write a `main()` function that demonstrates the classes by instantiating and displaying the values for both a `Rectangle` and a `Block`. Save the file as `RectangleAndBlock.cpp`.
+   b. Add a member function to the `Rectangle` class that computes the area of a `Rectangle` (length multiplied by width). Add a member function to `Block` that has the same name, but overrides the computation with a volume calculation (length by width by height). Write a `main()` function that demonstrates the classes. Save the file as `RectangleAndBlock2.cpp`.

+   2. Create a base class named `Book`. Data fields include title and author; functions include those that can set and display the fields. Derive two classes from the `Book` class: `Fiction`, which also contains a numeric grade reading level, and `NonFiction`, which contains a variable to hold the number of pages. The functions that set and display data field values for the subclasses should call the appropriate parent class functions to set and display the common fields, and include specific code pertaining to the new subclass fields. Write a `main()` function that demonstrates the use of the classes and their functions. Save the file as `Books.cpp`.

+   3. Create a class named `MusicalComposition` that contains fields for title, composer, and year written. Include a constructor that requires all three values and an appropriate display function. The child class `NationalAnthem` contains an additional field that holds the name of the anthem's nation. The child class constructor requires a value for this additional field. The child class also contains a display function. Write a `main()` function that instantiates objects of each class and demonstrates that the functions work correctly. Save the file as `Compositions.cpp`.

+   4. A `CollegeCourse` class includes fields representing department, course number, credit hours, and tuition. Its child, `LabCourse`, includes one more field that holds a lab fee charged in addition to the tuition. Create appropriate functions for these classes, and write a `main()` function that instantiates and uses objects of each class. Save the file as `Courses.cpp`.