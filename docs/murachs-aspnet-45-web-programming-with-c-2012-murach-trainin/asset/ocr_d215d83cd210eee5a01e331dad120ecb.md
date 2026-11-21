# The Future Value application after the user clicks the Calculate button

![](bbox=[0.15, 0.11, 0.68, 0.35])

# The Future Value application with error messages displayed

![](bbox=[0.15, 0.4, 0.68, 0.66])

# Description

+   - To calculate the Future Value of a monthly investment, the user selects a value in the drop-down list, enters values into the two text boxes, and clicks the Calculate button.
+   - If JavaScript is enabled in the browser, it is used to check the user's entries for validity. If the entries are valid, the form is submitted to the server, the future value is calculated, and the page is returned to the browser with the future value displayed. If the entries are invalid, error messages are displayed by the JavaScript and the form isn't submitted.
+   - If the user clicks on the Clear button, the form is submitted to the server, the drop-down list is reset to 50, the text boxes are cleared, and the page is returned to the browser.
+   - If JavaScript isn't enabled in the browser, the page is always submitted when the user clicks the Calculate button and the server does the validity checking.