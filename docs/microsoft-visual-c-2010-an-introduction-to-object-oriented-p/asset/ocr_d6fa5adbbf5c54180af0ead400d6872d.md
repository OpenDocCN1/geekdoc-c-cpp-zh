prompts the user to enter a minimum enrollment figure.
Display all School objects that have an enrollment at
least as large as the entered value. Save the program as
SchoolMinEnroll.cs.

+   a. Create a class named Friend. Its auto-implemented prop-
+   erties include those for the Friend’s name, phone number,
+   and three integers that together represent the Friend’s
+   birthday—month, day, and year. Write a program that
+   declares an array of eight Friend objects and prompts the
+   user to enter data about eight friends. Display the Friend
+   objects in alphabetical order by first name. Save the
+   program as FriendList.cs.

+   b. Modify the program created in Exercise 9a so that after
+   the list of Friend objects is displayed, the program
+   prompts the user for a specific Friend’s name and the
+   program displays the Friend’s birthday. Display an
+   appropriate message if the friend the user requests is not
+   found. Save the program as FriendBirthday.cs.

+   c. Modify the program in Exercise 9b so that after the
+   requested Friend’s birthday displays, the program
+   also displays a list of every Friend who has a
+   birthday in the same month. Save the program as
+   AllFriendsInSameMonth.cs.

+   a. Design a Job class for Harold’s Home Services. The class
+   contains four data fields—Job description (for example,
+   “wash windows”), time in hours to complete the Job
+   (for example, 3.5), per-hour rate charged for the Job
+   (for example, $25.00), and total fee for the Job (hourly rate
+   times hours). Include properties to get and set each field
+   except the total fee—that field will be read-only, and
+   its value is calculated each time either the hourly fee
+   or the number of hours is set. Overload the + operator
+   so that two Jobs can be added. The sum of two Jobs is
+   a new Job containing the descriptions of both original
+   Jobs (joined by “and”), the sum of the time in hours for
+   the original Jobs, and the average of the hourly rate for
+   the original Jobs. Write a Main() function that demon-
+   strates all the methods work correctly. Save the file as
+   Demojobs.cs.

+   b. Harold has realized that his method for computing the fee
+   for combined jobs is not fair. For example, consider the
+   following: