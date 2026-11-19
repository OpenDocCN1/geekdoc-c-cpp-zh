To do this exercise, you need to use forward class declarations (Section 2.10).

+   a. Write classes for Person, Position, and Employer, as described in Figure 2.6.
+   b. For Person::getPosition() and getEmployer(), create and return something funny if the person has not yet been hired by a company.
+   c. For the hire(...) function, set the Person's state so that future calls to getPosition() and getEmployer() give the correct result.
+   d. In the main() program, create at least two Employers: the “StarFleet Federation” and the “Borg.”
+   e. Create at least two employees: Jean-Luc Picard and Wesley Crusher.
+   f. For each class, write a toString() function that gives you a string representation of the object.
+   g. Write a main program that creates some objects and then prints out each company’s list of employees.

+   4. Critique the design shown in Figure 2.6. What problems do you see with it? In particular, how would you write Employer::getEmployees() or Position::getEmployer()? Suggest how to improve its design.

+   5. Define a class to represent a modern automobile as suggested by Figure 2.7.

![](bbox=[0.26, 0.57, 0.73, 0.71])

FIGURE 2.7 Hondurota

Here are some features of this class.

+   • In addition to the four named data members, the constructor should initialize the speed. Zero seems reasonable; it would be awkward to construct a moving automobile.