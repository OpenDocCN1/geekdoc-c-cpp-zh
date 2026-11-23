+   3. int *p; //This declares a pointer variable that can
+      *p = 17; //Hold a pointer to an int variable.
+      //Here, * is the dereference operator.
+      //This assigns 17 to the memory location pointed to by p.

+   4. 10 20
+      20 20
+      30 30

If you replace *p1 = 30; with *p2 = 30;, the output would be the same.

+   5. 10 20
+      20 20
+      30 20

+   6. delete p;

+   7. typedef int* NumberPtr;
+      NumberPtr my_point;

+   8. The new operator takes a type for its argument. new allocates space on the
+      freestore of an appropriate size for a variable of the type of the argument.
+      It returns a pointer to that memory (that is, a pointer to that new dynamic
+      variable), provided there is enough available memory in the freestore. If
+      there is not enough memory available in the freestore, your program ends.

+   9. typedef char* CharArray;

+   10. cout << "Enter 10 integers:\n";
+       for (int i = 0; i < 10; i++)
+           cin >> entry[i];

+   11. delete [] entry;

+   12. 0 1 2 3 4 5 6 7 8 9

+   13. 10 1 2 3 4 5 6 7 8 9

+   14. 0 1 2 3 4 5 6 7 8 9

+   15. 1 2 3 4 5 6 7 8 9

# PROGRAMMING PROJECTS

Visit www.myprogramminglab.com to complete many of these Programming Projects online and get instant feedback.

+   1. Do Programming Project 7 in Chapter 7 using a dynamic array. In this
+      version of the problem, use dynamic arrays to store the digits in each large
+      integer. Allow an arbitrary number of digits instead of capping the number
+      of digits at 20.