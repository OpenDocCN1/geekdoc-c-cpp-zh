```
GCDAlgorithms.FindGCDStein(firstNumber, secondNumber)); ... }
```

+   3. Build the solution and correct any errors:
+   * On the Build menu, click Build Solution. Correct any errors.

+   4. Run the GreatestCommonDivisor application:
+   * On the Debug menu, click Start Debugging.

+   5. In the GreatestCommonDivisor application, in the MainWindow window, in the first two boxes, type the values 298467352 and 569484 and then click Find GCD (2 Integers). Verify that the value 4 is displayed in both labels.

+   6. Close the GreatestCommonDivisor application:
+   * On the Debug menu, click Stop Debugging.

+   7. Open the GCDAlgorithmsTest.cs file:
+   * In Solution Explorer, double-click GCDAlgorithmsTest.cs.

+   8. At the end of the GCDAlgorithmsTest class, locate the TODO Exercise 3, Task 2 comment, remove the comment, and then add a test method called FindGCDSteinTest. Your code should resemble the following code example.

```
... [TestMethod()] public void FindGCDSteinTest() { ... }
```

+   9. In the FindGCDSteinTest method, declare three variables called u, v, and expected, and assign them values 298467352, 569484, and 4 respectively. Your code should resemble the following code example.

```
[TestMethod()] public void FindGCDSteinTest() { int u = 298467352; int v = 569484;
```