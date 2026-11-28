Figure 6-8 illustrates that a parameter variable's storage location in memory is separate from that of the original argument.

# Figure 6-8

![](bbox=[0.253, 0.176, 0.746, 0.353])

> **NOTE:** Later in this chapter you will learn ways to give a function access to its original arguments.

# Checkpoint

+   6.5 Indicate which of the following is the function prototype, the function header, and the function call:
+   void showNum(double num)
+   void showNum(double);
+   showNum(45.67);

+   6.6 Write a function named timesTen. The function should have an integer parameter named number. When timesTen is called, it should display the product of number times 10. (Note: just write the function. Do not write a complete program.)

+   6.7 Write a function prototype for the timesTen function you wrote in question 6.6.

+   6.8 What is the output of the following program?
+   #include <iostream>
+   using namespace std;
+   void showDouble(int value); // Function prototype
+   int main()
+   {
+      int num;
+      for (num = 0; num < 10; num++)
+         showDouble(num);
+      return 0;
+   }
+   // Definition of function showDouble
+   void showDouble(int value)
+   {
+      cout << value << " " << (value * 2) << endl;
+   }