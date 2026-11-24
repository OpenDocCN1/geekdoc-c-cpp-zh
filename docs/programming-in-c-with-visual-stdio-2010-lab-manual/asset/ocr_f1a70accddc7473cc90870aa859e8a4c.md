# Task 4: Test the application

1. Build and run the application in Debug mode to test your code. Use the test values shown in the following table, and verify that the binary representations are generated and displayed.

| Test value | Expected result |
| :--- | :--- |
| 0 | 0 |
| 1 | 1 |
| -1 | Message box appears with the message “Please enter a positive number or zero” |
| 10.5 | Message box appears with the message “TextBox does not contain an integer” |
| Fred | Message box appears with the message “TextBox does not contain an integer” |
| 4 | 100 |
| 999 | 1111100111 |
| 65535 | 1111111111111111 |
| 65536 | 10000000000000000 |

+   a. On the Debug menu, click Start Debugging.

+   b. Enter the first value in the Test value column in the table in the TextBox control, and then click Calculate.

+   c. Verify that the result matches the text in the Expected result column.

+   d. Repeat steps b and c for each row in the table.

+   2. Close the application and return to Visual Studio:

+   • On the Debug menu, click Stop Debugging.