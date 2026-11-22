+   9. 2000 (second condition is met)
+   10. 2000, the second if statement.
+   11. when grade is 'c':
+       within the range, Price = 300
+       when grade is 'h':
+       The switch statement is skipped so the output printed depends on the
+       previous value of price (which may be garbage).
+       when grade is 'f':
+       Too high! Outside the range.
+   12. A nested if statement is on the left; a sequence of if statements is on the
+       right. On the left p becomes 18; on the right p becomes 17.
+   13. a. 1
+       b. no
+       c. !(1 && (30 % 10 >= 0) && (30 % 10 <= 3))
+       0 || (30 % 10 < 0) || (30 % 10 > 3)

# Review Questions

+   1. Making a decision between two alternative courses of action is usually implemented with a(n) ________ statement in C.
+   2. Trace the following program fragment; indicate which function will be called if a data value of 102 is entered.
+      printf("Enter the speed: ");
+      scanf("%d", &speed);
+      if (speed > 105)
+          safe();
+      else
+          unsafe();
+   3. Write a multiple-alternative if statement to display a message indicating the designation of an employee based on the employee's number of years of experience (0–3, under probation; 4–8, junior staff; 9–15, senior staff; more than 15, manager). Print a message to indicate bad data as well.
+   4. Write a switch statement to select an operation based on the value of incentive. Increment total_annual by annual_incentive if incentive is 'a' or 'b'; increment total_monthly by monthly_incentive if incentive is 'd'; or increment total_weekly by weekly_incentive if incentive is 'e' or 'f'. Do nothing if incentive is 'x'. Display an error message if the value of incentive is not one of these eight letters.
+   5. Write an if statement that displays an acceptance message for an astronaut candidate if the person's weight is between the values of opt_min and opt_max