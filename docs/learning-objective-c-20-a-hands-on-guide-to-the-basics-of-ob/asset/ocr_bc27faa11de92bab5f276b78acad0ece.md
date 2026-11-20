+   5. Create the following mutable array:
+   
+   ```objc
+   NSMutableArray *animalArray =
+       [NSMutableArray arrayWithObjects: @"Lion", @"Tiger",
+                                       @"Elephant", @"Duck", @"Rhinoceros", nil];
+   ```
+   
+   Iterate over `animalArray` using a `for ... in` loop and try to remove all the strings that are more than five characters long from the array. Do this directly from within your `for ... in` loop. What happens?

+   6. Using the array from the previous exercise, write a program that correctly removes any string that is longer than five characters from the array. Show that your code works by logging the `animalArray` before and after removing the strings with a statement like:
+   
+   ```objc
+   NSLog(@"%@", [animalArray description]);
+   ```
+   
+   Your solution should still use a `for ... in` loop.

+   7. Create an array that holds three strings; for example:
+   
+   ```objc
+   NSArray *duckArray =
+       [NSArray arrayWithObjects: @"Huey", @"Dewie",
+                                 @"Louie", nil];
+   ```
+   
+   Next, set up `@try/@catch/@finally` blocks. The `@catch` block should catch an `NSException` object and log the exception name and reason. The `@finally` block should contain a logging statement so you can tell if it has been block executed. Put another logging statement after the `@try/@catch/@finally` blocks.
+   
+   Put a statement that accesses the array inside the `@try` block. Try to access the array element at index 2. Verify that the code in the `@finally` block is executed.
+   
+   Next, change your code and attempt to access the array element at index 3. What happens?