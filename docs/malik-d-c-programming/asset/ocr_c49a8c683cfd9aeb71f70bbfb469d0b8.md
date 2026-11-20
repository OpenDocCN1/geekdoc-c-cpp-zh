Line 2 outputs the value of number before calling the function funcValueParam; the statement in Line 3 calls the function funcValueParam. The value of the variable number is then passed to the formal parameter num. Control now transfers to the function funcValueParam.

The statement in Line 5 outputs the value of num before changing its value. The statement in Line 6 changes the value of num to 15; the statement in Line 7 outputs the value of num. After this statement executes, the function funcValueParam exits and control goes back to the function main.

The statement in Line 4 outputs the value of number after calling the function funcValueParam. The sample run shows that the value of number (Lines 2 and 4) remains the same even though the value of its corresponding formal parameter num was changed within the function FuncValueParam.

The output shows the sequence in which the statements execute.

After copying data, a value parameter has no connection with the actual parameter, so a value parameter cannot pass any result back to the calling function. When the function executes, any changes made to the formal parameters do not in any way affect the actual parameters. The actual parameters have no knowledge of what is happening to the formal parameters. Thus, value parameters cannot pass information outside of the function. Value parameters provide only a one-way link from the actual parameters to the formal parameters. Hence, functions with only value parameters have limitations.

# # Reference Variables as Parameters

The program in Example 6-12 illustrates how a value parameter works. On the other hand, suppose that a formal parameter is a reference parameter. Because a reference parameter receives the address (memory location) of the actual parameter, reference parameters can pass one or more values from a function and can change the value of the actual parameter.

Reference parameters are useful in three situations:

+   - When the value of the actual parameter needs to be changed
+   - When you want to return more than one value from a function (recall that the return statement can return only one value)
+   - When passing the address would save memory space and time relative to copying a large amount of data

The first two situations are illustrated throughout this book. Chapters 8 and 10 discuss the third situation, when arrays and classes are introduced.

Recall that when you attach & after the dataType in the formal parameter list of a function, the variable following that dataType becomes a reference parameter.