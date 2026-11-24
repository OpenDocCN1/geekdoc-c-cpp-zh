![](bbox=[0.115, 0.09, 0.485, 0.19])

Execution of this call is complete. The value of toPtr is returned to the preceding call.

Call 2: Execution of this call resumes by assigning the returned function value (the address of the third node) to toPtr->link.

![](bbox=[0.115, 0.315, 0.485, 0.41])

Execution of this call is complete. The value of toPtr is returned to the preceding call.

Call 1: Execution of this call resumes by assigning the returned function value (the address of the second node) to toPtr->link.

![](bbox=[0.115, 0.525, 0.56, 0.62])

Execution of this call is complete. Because this is the nonrecursive call, the value of toPtr is returned to the assignment statement containing the original call. The variable newListPtr now points to a copy of the original list.

# QUICK CHECK

![](bbox=[0.46, 0.77, 0.53, 0.82])

18.5.1 In writing a recursive algorithm that outputs the values in a linked