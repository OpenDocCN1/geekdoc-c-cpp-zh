![](bbox=[0.15, 0.1, 0.85, 0.54])

Figure 10.16 Evolution of stack frames for sum_first_naturals(4).

# 10.3.2 Stack traces

Another important concept useful for debugging is a **stack trace**, which is a description of the program stack at a particular moment during the execution of a program. Most programming languages provide functionality for displaying a stack trace. For instance, stack tracing can be carried out in Python through the traceback module. In addition, stack traces are often printed when a program generates a runtime error. Consider replacing the addition operator in line 6 of Listing 10.1 by a subtraction: `s = s - u[i]*v[i]`, which is obviously incorrect (the other functions would also be erroneous since they rely on `dot_product`). For instance, trying to compute the Euclidean norm of a (nonzero) vector leads to a runtime error, since the program would try to compute the square root of a negative number. When running the code the standard Python interpreter would print a message similar to: