# The Order page with a tracepoint in the Breakpoint Settings window

![](bbox=[0.15, 0.1, 0.8, 0.45])

# Output from the tracepoint in the Output window

![](bbox=[0.15, 0.49, 0.8, 0.6])

# Description

+   - A tracepoint is a special type of breakpoint that lets you perform an action. When ASP.NET encounters a tracepoint, it performs the action. Then, it continues execution if the Continue Execution option is checked or enters break mode if it isn’t.
+   - You typically use tracepoints to print messages to the Output window. A message can include text, values, and special keywords. To include the value of a variable or other expression, place the variable or expression inside curly braces.
+   - To set a tracepoint, right-click on a statement and choose Breakpoint→Insert Tracepoint. Then, complete the Breakpoint Settings section and click Close. You can also convert an existing breakpoint to a tracepoint by pointing to its indicator and then clicking the Settings icon.
+   - If program execution will continue after the tracepoint action is performed, the tracepoint will be marked with a large red diamond, as shown above. Otherwise, it will be marked like any other breakpoint.