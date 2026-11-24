```
##
# Compute the discount for a given purchase.
#
# Obtain the original price.
originalPrice = float(input("Original price before discount: "))
# Determine the discount rate.
if originalPrice < 128 :
    discountRate = 0.92
else :
    discountRate = 0.84
# Compute and print the discount.
discountedPrice = discountRate * originalPrice
print("Discounted price: %.2f" % discountedPrice)
```

# WORKED EXAMPLE 3.1 Extracting the Middle

![](bbox=[0.07, 0.43, 0.18, 0.5])

**Problem Statement** Your task is to extract a string containing the middle character from a given string. For example, if the string is "crate", the result is the string "a". However, if the string has an even number of letters, extract the middle two characters. If the string is "crates", the result is "at".

+   **Step 1** Decide on the branching condition.
+   
+   We need to take different actions for strings of odd and even length. Therefore, the condition is
+   
+   **Is the length of the string odd?**
+   
+   In Python, you use the remainder of division by 2 to find out whether a value is even or odd. Then the test becomes
+   
+   `len(string) % 2 == 1`

+   **Step 2** Give pseudocode for the work that needs to be done when the condition is true.
+   
+   We need to find the position of the middle character. If the length is 5, the position is 2.
+   
+   |c | r | a | t | e|
+   |---|---|---|---|---|
+   |0 | 1 | 2 | 3 | 4|
+   
+   In general,
+   
+   `position = len(string) / 2 (with the remainder discarded)`
+   `result = string[position]`

+   **Step 3** Give pseudocode for the work (if any) that needs to be done when the condition is *not* true.
+   
+   Again, we need to find the position of the middle characters. If the length is 6, the starting position is 2, and the ending position is 3. That is, we would call
+   
+   `result = string[2] + string[3]`
+   
+   |c | r | a | t | e | s|
+   |---|---|---|---|---|---|
+   |0 | 1 | 2 | 3 | 4 | 5|