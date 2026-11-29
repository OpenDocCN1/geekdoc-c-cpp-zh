Encapsulate Global References

In the previous example, we put the functions in a class and made them virtual. Could we have done it some other way? Yes, we could have made free functions that delegate to other free functions or added them to a new class as static functions, but neither of those approaches would have given us good seams. We would have had to use the link seam (36) or the preprocessing seam (33) to substitute one implementation for another. When we use the class and virtual function approach and parameterize the class, the seams that we have are explicit and easy to manage.

# Steps

To Encapsulate Global References, follow these steps:

+   1. Identify the globals that you want to encapsulate.
+   2. Create a class that you want to reference them from.
+   3. Copy the globals into the class. If some of them are variables, handle their initialization in the class.
+   4. Comment out the original declarations of the globals.
+   5. Declare a global instance of the new class.
+   6. Lean on the Compiler (315) to find all the unresolved references to the old globals.
+   7. Precede each unresolved reference with the name of the global instance of the new class.
+   8. In places where you want to use fakes, use Introduce Static Setter (372), Parameterize Constructor (379), Parameterize Method (383) or Replace Global Reference with Getter (399).