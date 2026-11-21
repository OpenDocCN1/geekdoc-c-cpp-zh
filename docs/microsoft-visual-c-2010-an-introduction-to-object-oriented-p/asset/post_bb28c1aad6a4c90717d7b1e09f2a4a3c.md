
constructor and the other to use the constructor that requires arguments. Also display the GirlScout motto. Save the class as **DemoScouts.cs**.

- 6. a. Create a class named Taxpayer. Data fields for Taxpayer objects include the Social Security number (use a string for the type, but do not use dashes within the number), the yearly gross income, and the tax owed. Include a property with get and set accessors for the first two data fields, but make the tax owed a read-only property. The tax should be calculated whenever the income is set. Assume the tax is 15% of income for incomes under $30,000 and 28% for incomes that are $30,000 or higher. Write a program that declares an array of ten Taxpayer objects. Prompt the user for data for each object and display the ten objects. Save the program as **TaxPayerDemo.cs**.

- 6. b. Modify the Taxpayer class so its objects are comparable to each other based on tax owed. Modify the TaxPayerDemo application so that after the ten objects are displayed, they are sorted in order by the amount of tax owed; then display the objects again. Save the program as **TaxPayerDemo2.cs**.

- 7. Create a class named Car with auto-implemented properties for the vehicle ID number, make, model, color, and value of a Car object. Write a DisplayFleet() method that accepts any number of Car objects, displays their values, and displays the total value of all Car objects passed to the method. Write a Main() method that declares five Car objects and assigns values to each, then calls DisplayFleet() three times—passing three, four, and five Car objects in successive calls. Save the program as **CarsDemo.cs**.

- 8. a. Create a class named School that contains fields for the School name and number of students enrolled and properties for each field. Also, include an IComparable.CompareTo() method so that School objects can be sorted by enrollment. Write a program that allows a user to enter information about five School objects. Display the School objects in order of enrollment size from smallest to largest School. Save the program as **SchoolsDemo.cs**.

- 8. b. Modify the program created in Exercise 8a so that after the School objects are displayed in order, the program prompts the user to enter a minimum enrollment figure. Display all School objects that have an enrollment at least as large as the entered value. Save the program as SchoolMinEnroll.cs.

- 9. a. Create a class named Friend. Its auto-implemented properties include those for the Friend’s name, phone number, and three integers that together represent the Friend’s birthday—month, day, and year. Write a program that declares an array of eight Friend objects and prompts the user to enter data about eight friends. Display the Friend objects in alphabetical order by first name. Save the program as FriendList.cs.

- 9. b. Modify the program created in Exercise 9a so that after the list of Friend objects is displayed, the program prompts the user for a specific Friend’s name and the program displays the Friend’s birthday. Display an appropriate message if the friend the user requests is not found. Save the program as FriendBirthday.cs.

- 9. c. Modify the program in Exercise 9b so that after the requested Friend’s birthday displays, the program also displays a list of every Friend who has a birthday in the same month. Save the program as AllFriendsInSameMonth.cs.

- 10. a. Design a Job class for Harold’s Home Services. The class contains four data fields—Job description (for example, “wash windows”), time in hours to complete the Job (for example, 3.5), per-hour rate charged for the Job (for example, $25.00), and total fee for the Job (hourly rate times hours). Include properties to get and set each field except the total fee—that field will be read-only, and its value is calculated each time either the hourly fee or the number of hours is set. Overload the + operator so that two Jobs can be added. The sum of two Jobs is a new Job containing the descriptions of both original Jobs (joined by “and”), the sum of the time in hours for the original Jobs, and the average of the hourly rate for the original Jobs. Write a Main() function that demonstrates all the methods work correctly. Save the file as DemoJobs.cs.

- 10. b. Harold has realized that his method for computing the fee for combined jobs is not fair. For example, consider the following:
  - His fee for painting a house is $100 per hour. If a job takes ten hours, he earns $1000.
  - His fee for dog walking is $10 per hour. If a job takes 1 hour, he earns $10.
  - If he combines the two jobs and works a total of 11 hours, he earns only the average-rate of $55 per hour, or $605.

Devise an improved, weighted method for calculating Harold's fees for combined Jobs and include it in the overloaded operator+() method. Write a Main() function that demonstrates all the methods in the class work correctly. Save the file as DemoJobs.cs.

- 11. a. Create a Fraction class with fields that hold a whole number, a numerator, and a denominator. In addition:
  - Create properties for each field. The set accessor for the denominator should not allow a 0 value; the value defaults to 1.
  - Add three constructors. One takes three parameters for a whole number, numerator, and denominator. Another accepts two parameters for the numerator and denominator; when this constructor is used, the whole number value is 0. The last constructor is parameterless; it sets the whole number and numerator to 0 and the denominator to 1. (After construction, Fractions do not have to be reduced to proper form. For example, even though 3/9 could be reduced to 1/3, your constructors do not have to perform this task.)
  - Add a Reduce() method that reduces a Fraction if it is in improper form. For example, 2/4 should be reduced to 1/2.
  - Add an operator+() method that adds two Fractions. To add two fractions, first eliminate any whole number part of the value. For example, 2 1/4 becomes 9/4 and 1 3/5 becomes 8/5. Find a common denominator and convert the fractions to it. For example, when adding 9/4 and 8/5, you can convert them to 45/20 and 32/20. Then you can add the numerators, giving 77/20. Finally, call the Reduce() method to reduce the result, restoring any whole number value so the fractional part of the number is less than 1. For example, 77/20 becomes 3 17/20.
  - Include a function that returns a string that contains a Fraction in the usual display format—the whole number, a space, the numerator, a slash (/), and a denominator. When the whole number is 0, just the Fraction part of the value should be displayed (for example, 1/2 instead of 0 1/2). If the numerator is 0, just the whole number should be displayed (for example, 2 instead of 2 0/3).

Write a Main() method that instantiates several Fractions and demonstrate that all the methods work correctly. Save the program as FractionDemo.cs.

- 11. b. Add an operator*() method to the Fraction class created in Exercise 11a so that it correctly multiplies two Fractions. The result should be in proper, reduced format. Demonstrate that the method works correctly. Save the program as FractionDemo2.cs.

- 11. c. Create an array of four Fractions. Prompt the user for values for each. Display every possible combination of addition results and every possible combination of multiplication results for each Fraction pair (that is, each type will have 16 results). Save the program as FractionDemo3.cs.

## Debugging Exercises

Each of the following files saved in the Chapter.09 folder of your downloadable student files has syntax and/or logical errors. In each case, determine the problem and fix the program. After you correct the errors, save each file using the same filename preceded with “Fixed.” For example, DebugNine1.cs will become FixedDebugNine1.cs.

- a. DebugNine1.cs
- b. DebugNine2.cs
- c. DebugNine3.cs
- d. DebugNine4.cs

## Up For Discussion

- 1. In this chapter, you learned that instance data and methods belong to objects (which are class members), but that static data and methods belong to a class as a whole. Consider the
