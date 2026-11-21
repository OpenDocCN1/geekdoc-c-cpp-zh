+   6. On the Build menu, click Rebuild Solution.
+   
+   The solution fails to build, and the compiler reports the following error in the Error List window:
+   
+   Cannot implicitly convert type 'ComplexNumbers.Complex' to 'int'. An explicit conversion exists (are you missing a cast?)
+   
+   The operator that converts from a Complex object to an int is an explicit conversion operator, so you must specify a cast.

+   7. Modify the statement that attempts to store a Complex value in an int variable to use a cast, like this:
+   
+   int tempInt = (int)temp;

+   8. On the Debug menu, click Start Without Debugging. Verify that the solution now builds, and that the final four statements output are these:
+   
+   Current value of temp is (2 * 0i)
+   Comparison after conversion: temp == 2
+   Value after adding 2: temp = (4 + 0i)
+   Int value after conversion: tempInt = 4

+   9. Close the application, and return to Visual Studio 2010.

In this chapter, you learned how to overload operators and provide functionality specific to a class or structure. You implemented a number of common arithmetic operators, and you also created operators that enable you to compare instances of a class. Finally, you learned how to create implicit and explicit conversion operators.

+   ■ If you want to continue to the next chapter
+   
+   Keep Visual Studio 2010 running, and turn to Chapter 22.

+   ■ If you want to exit Visual Studio 2010 now
+   
+   On the File menu, click Exit. If you see a Save dialog box, click Yes and save the project.