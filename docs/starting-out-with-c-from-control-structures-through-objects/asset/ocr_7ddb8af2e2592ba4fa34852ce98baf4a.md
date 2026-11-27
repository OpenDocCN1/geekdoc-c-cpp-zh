setLab: This function should accept the address of a GradedActivity object as its argument. This object should already hold the student's score for the lab activity. Element 0 of the grades array should reference this object.

setPassFailExam: This function should accept the address of a PassFailExam object as its argument. This object should already hold the student's score for the pass/fail exam. Element 1 of the grades array should reference this object.

setEssay: This function should accept the address of an Essay object as its argument. (See Programming Challenge 6 for the Essay class. If you have not completed Programming Challenge 6, use a GradedActivity object instead.) This object should already hold the student's score for the essay. Element 2 of the grades array should reference this object.

setPassFailExam: This function should accept the address of a FinalExam object as its argument. This object should already hold the student's score for the final exam. Element 3 of the grades array should reference this object.

print: This function should display the numeric scores and grades for each element in the grades array.

Demonstrate the class in a program.

# 12. Ship, CruiseShip, and CargoShip Classes

Design a Ship class that has the following members:

+   • A member variable for the name of the ship (a string)
+   • A member variable for the year that the ship was built (a string)
+   • A constructor and appropriate accessors and mutators
+   • A virtual print function that displays the ship's name and the year it was built.

Design a CruiseShip class that is derived from the Ship class. The CruiseShip class should have the following members:

+   • A member variable for the maximum number of passengers (an int)
+   • A constructor and appropriate accessors and mutators
+   • A print function that overrides the print function in the base class. The CruiseShip class's print function should display only the ship's name and the maximum number of passengers.

Design a CargoShip class that is derived from the Ship class. The CargoShip class should have the following members:

+   • A member variable for the cargo capacity in tonnage (an int).
+   • A constructor and appropriate accessors and mutators.
+   • A print function that overrides the print function in the base class. The CargoShip class's print function should display only the ship's name and the ship's cargo capacity.

Demonstrate the classes in a program that has an array of Ship pointers. The array elements should be initialized with the addresses of dynamically allocated Ship,