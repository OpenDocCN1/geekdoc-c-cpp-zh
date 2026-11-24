Compound statements consist of a header and a statement block.

Special Topic 2.3). Some constructs in Python are **compound statements**, which span multiple lines and consist of a **header** and a **statement block**. The if statement is an example of a compound statement.

```
if totalSales > 100.0 : # The header ends in a colon.
    discount = totalSales * 0.05 # Lines in the block are indented to the same level
    totalSales = totalSales - discount
    print("You received a discount of ", discount)
```

Compound statements require a colon (:) at the end of the header. The statement block is a group of one or more statements, all of which are indented to the same indentation level. A statement block begins on the line following the header and ends at the first statement indented less than the first statement in the block. You can use any number of spaces to indent statements within a block, but all statements within the block must have the same indentation level. Note that comments are not statements and thus can be indented to any level.

Statement blocks, which can be nested inside other blocks, signal that one or more statements are part of the given compound statement. In the case of the if construct, the statement block specifies the instructions that will be executed if the condition is true or skipped if the condition is false.

![](bbox=[0.1, 0.4, 0.26, 0.48])

+   1. In some Asian countries, the number 14 is considered unlucky. Some building owners play it safe and skip both the thirteenth and the fourteenth floor. How would you modify the sample program to handle such a building?

+   2. Consider the following if statement to compute a discounted price:
+   ```
+   if originalPrice > 100 :
+       discountedPrice = originalPrice - 20
+   else :
+       discountedPrice = originalPrice - 10
+   ```
+   What is the discounted price if the original price is 95? 100? 105?

+   3. Compare this if statement with the one in Self Check 2:
+   ```
+   if originalPrice < 100 :
+       discountedPrice = originalPrice - 10
+   else :
+       discountedPrice = originalPrice - 20
+   ```
+   Do the two statements always compute the same value? If not, when do the values differ?

+   4. Consider the following statements to compute a discounted price:
+   ```
+   discountedPrice = originalPrice
+   if originalPrice > 100 :
+       discountedPrice = originalPrice - 10
+   ```
+   What is the discounted price if the original price is 95? 100? 105?

+   5. The variables fuelAmount and fuelCapacity hold the actual amount of fuel and the size of the fuel tank of a vehicle. If less than 10 percent is remaining in the tank, a status light should show a red color; otherwise it shows a green color. Simulate this process by printing out either “red” or “green”.