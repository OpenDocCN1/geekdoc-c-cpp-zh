# Problem-Solving Case Study

for that reading. Low contains the lowest value, lowNumber holds the number of that reading, and lowRelative has the corresponding relative value.

# ASSUMPTIONS: At least 12 real numbers will be input, and all will be within the proper range.

# Main Module

+   Initialize process
+   Initialize loop ending condition
+   WHILE readingNumber <= 12 DO
+       Update process
+       Update ending condition
+   Print high and low readings
+   Close file

# Initialize Process

+   Open input file
+   IF not opened okay
+       Write error message
+       Return 1
+   Print heading for output
+   Get baseValue
+   Print readingNumber 1, baseValue, relativeValue 0.0
+   Set high to baseValue
+   Set highNumber to 1
+   Set highRelative to 0.0
+   Set low to baseValue
+   Set lowNumber to 1
+   Set lowRelative to 0.0

# Initialize Loop Ending Condition

+   Set readingNumber to 2

# Update Process

+   Get current
+   Set relative to current - baseValue
+   Print readingNumber, current, relative
+   Check for new high
+   Check for new low