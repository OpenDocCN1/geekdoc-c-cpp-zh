In the application in Figure 5-4, the variable used as a subscript, x, is set to 0 and the Boolean variable isValidItem is false. In the shaded portion of the figure, while the subscript remains smaller than the length of the array of valid item numbers, and while the user’s requested item does not match a valid item, the subscript is increased so that subsequent array values can be tested. The while loop ends when a match is found or the array tests have been exhausted, whichever comes first. When the loop ends, if x is not equal to the size of the array, then a valid item has been found and its price can be retrieved from the prices array; Figure 5-5 shows two executions of the program. In the first execution, a match is found; in the second, an invalid item number is entered, so no match is found.

![](bbox=[0.21, 0.3, 0.65, 0.47])

Figure 5-5 Two executions of the FindPriceWithWhileLoop application

+   1. You can use a `for`, `foreach`, or `while` loop to search through an array for an exact match.
+   2. A parallel array has the same number of elements as another array, and corresponding data.
+   3. When you search an array for an exact match in a parallel array, you must perform a loop as many times as there are elements in the arrays.

# SEARCHING AN ARRAY FOR A RANGE MATCH

Searching an array for an exact match is not always practical. For example, suppose your mail-order company gives customer discounts based on the quantity of items ordered. Perhaps no discount is given for any order of fewer than a dozen items, but increasing discounts are available for orders of increasing quantities, as shown in Figure 5-6.