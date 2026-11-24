Functions are created for the operations allowed on these data types. These user-defined data types along with the defined functions can be used for the efficient storage and manipulation of the data.

+   2. What are aggregate types?
+   Aggregate types represent multiple values of the same type or of different types. Aggregate types include arrays and structures. Arrays are used to represent multiple values of the same type, while structures are used to represent multiple values of the same type or of different types.

+   3. Like structure type, union type also contains a number of members, possibly of different types. Then, why does the aggregate type not include union type?
+   Aggregate type does not include a union type because an object of a union type can contain only one member at a time.

+   4. What are anonymous structures?
+   Unnamed structures are known as anonymous structures. The tag-names are not specified while defining anonymous structures.

+   5. Consider the following piece of code:
+   ```c
+   struct complex
+   {
+   int re;
+   int im;
+   }
+   main()
+   {
+   struct complex nol=(2.3), n02=(4.5);
+   printf("The sum of complex numbers is %f+%di",nol.re+n02.re, nol.im+n02.im);
+   }
+   ```

We know that the structure-type definition is a statement and must be terminated with a semicolon. However, Turbo C 3.0 compiler on compiling the above-mentioned code gives no error, although the structure-type definition is not terminated with a semicolon. Why? Can it be avoided to terminate a structure definition with a semicolon?

The Turbo C 3.0 compiler does not show any error because it interprets the structure-type definition as a return type of the function main. This does not mean that the structure definition should not be terminated with a semicolon. The missing semicolon at the end of a structure definition would lead to a compilation error in the following cases:

+   1. Some compilers (e.g. Borland Turbo C 4.5) do not allow the return type of the function main to be any other type except int. In such cases, the mentioned piece of code on compilation gives an error. Hence, the mentioned piece of code will not work with all the compilers.

+   2. If there is some declaration statement present after the structure definition with a missing terminating semicolon (as shown below), there will be a compilation error even if it is compiled with a Borland Turbo C 3.0 compiler.
+   ```c
+   struct complex
+   {
+   int re;
+   int im;
+   } //\*The missing semicolon will lead to a compilation error
+   int somevariable; //\*Declaration statement
+   main()
+   ```