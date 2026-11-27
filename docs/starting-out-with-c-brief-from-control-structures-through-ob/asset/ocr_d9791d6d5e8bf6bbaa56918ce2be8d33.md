# 5. Time Clock

Design a class named `TimeClock`. The class should be derived from the `MilTime` class you designed in Programming Challenge 4. The class should allow the programmer to pass two times to it: starting time and ending time. The class should have a member function that returns the amount of time elapsed between the two times. For example, if the starting time is 900 hours (9:00 am), and the ending time is 1300 hours (1:00 pm), the elapsed time is 4 hours.

**Input Validation:** The class should not accept hours greater than 2359 or less than 0.

# 6. Essay class

Design an `Essay` class that is derived from the `GradedActivity` class presented in this chapter. The `Essay` class should determine the grade a student receives on an essay. The student's essay score can be up to 100, and is determined in the following manner:

+   - Grammar: 30 points
+   - Spelling: 20 points
+   - Correct length: 20 points
+   - Content: 30 points

Demonstrate the class in a simple program.

# 7. PersonData and CustomerData classes

Design a class named `PersonData` with the following member variables:

+   - lastName
+   - firstName
+   - address
+   - city
+   - state
+   - zip
+   - phone

Write the appropriate accessor and mutator functions for these member variables.

Next, design a class named `CustomerData`, which is derived from the `PersonData` class. The `CustomerData` class should have the following member variables:

+   - customerNumber
+   - mailingList

The `customerNumber` variable will be used to hold a unique integer for each customer. The `mailingList` variable should be a bool. It will be set to `true` if the customer wishes to be on a mailing list, or `false` if the customer does not wish to be on a mailing list. Write appropriate accessor and mutator functions for these member variables. Demonstrate an object of the `CustomerData` class in a simple program.

# 8. PreferredCustomer Class

A retail store has a preferred customer plan where customers may earn discounts on all their purchases. The amount of a customer's discount is determined by the amount of the customer's cumulative purchases in the store.

+   - When a preferred customer spends $500, he or she gets a 5% discount on all future purchases.