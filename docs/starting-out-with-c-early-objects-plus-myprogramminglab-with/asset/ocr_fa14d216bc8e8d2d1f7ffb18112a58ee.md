# 54. If the items on the following list appeared in a problem domain description, which would be potential classes?

+   Animal
+   Inoculate
+   Doctor
+   Patient
+   Medication
+   Operate
+   Invoice
+   Client
+   Nurse
+   Advertise
+   Measure
+   Customer

# 55. Look at the following description of a problem domain:

The bank offers the following types of accounts to its customers: savings accounts, checking accounts, and money market accounts. Customers are allowed to deposit money into an account (thereby increasing its balance), withdraw money from an account (thereby decreasing its balance), and earn interest on the account. Each account has an interest rate.

+   A) Identify the potential classes in this problem domain.
+   B) Refine the list to include only the necessary class or classes for this problem.
+   C) Identify the responsibilities of the class or classes.

# Soft Skills

Working in a team can often help individuals better understand new ideas related to programming. Others can explain things that you do not understand. Also, you will find that by explaining something to someone else, you actually understand it better.

56. Write down one question you have about the object-oriented programming material from Chapter 7. For example, you could mention something you want explained about how classes are designed and created, about how objects are related to classes, or about how overloaded constructors work. Then form a group with three to four other students. Each person in the group should participate in answering the questions posed by the other members of the group.

# Programming Challenges

# 1. Date

Design a class called Date that has integer data members to store month, day, and year. The class should have a three-parameter default constructor that allows the date to be set at the time a new Date object is created. If the user creates a Date object without passing any arguments, or if any of the values passed are invalid, the default values of 1, 1, 2001 (i.e., January 1, 2001) should be used. The class should have member functions to print the date in the following formats:

+   3/15/13
+   March 15, 2013
+   15 March 2013

Demonstrate the class by writing a program that uses it. Be sure your program only accepts reasonable values for month and day. The month should be between 1 and 12. The day should be between 1 and the number of days in the selected month.