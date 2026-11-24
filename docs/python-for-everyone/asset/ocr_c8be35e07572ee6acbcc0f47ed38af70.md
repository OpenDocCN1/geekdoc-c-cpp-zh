# Table 9 Format Specifier Examples

| Format String | Sample Output | Comments |
|---|---|---|
| "%d" | 2 4 | Use d with an integer. |
| "%5d" |   2   4 | Spaces are added so that the field width is 5. |
| "%05d" | 0 0 0 2 4 | If you add 0 before the field width, zeroes are added instead of spaces. |
| "Quantity:%5d" | Q u a n t i t y :   2 4 | Characters inside a format string but outside a format specifier appear in the output. |
| "%f" | 1 . 2 1 9 9 7 | Use f with a floating-point number. |
| "%.2f" | 1 . 2 2 | Prints two digits after the decimal point. |
| "%7.2f" |   1 . 2 2 | Spaces are added so that the field width is 7. |
| "%s" | H e l l o | Use s with a string. |
| "%d %2f" | 2 4   1 . 2 2 | You can format multiple values at once. |
| "%9s" |   H e l l o | Strings are right-justified by default. |
| "%-9s" | H e l l o     | Use a negative field width to left-justify. |
| "%%" | 2 4 % | To add a percent sign to the output, use %%. |

+   22. Write statements to prompt for and read the user's age.
+   23. What is problematic about the following statement sequence?
+   userInput = input("Please enter the unit price: ")
+   unitPrice = int(userInput)
+   24. What is problematic about the following statement sequence?
+   userInput = input("Please enter the number of cans")
+   cans = int(userInput)
+   25. What is the output of the following statement sequence?
+   volume = 10
+   print("The volume is %5d" % volume)
+   26. Using the string format operator, print the values of the variables bottles and cans so that the output looks like this:
+   Bottles: 8
+   Cans: 24
+   The numbers to the right should line up. (You may assume that the numbers are integers and have at most 8 digits.)

**Practice It** Now you can try these exercises at the end of the chapter: R2.10, P2.6, P2.7.