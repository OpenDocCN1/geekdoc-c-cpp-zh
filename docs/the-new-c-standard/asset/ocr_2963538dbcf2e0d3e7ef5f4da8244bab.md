# **Other Languages**

Some languages (e.g., Pascal) support nested functions and what are known as non-local goto statements. Within a body of a nested function it is possible to perform non-local goto to a label visible in the body of an outer function. Fortran supports what is known as an alternative return. This kind of return (it is only supported for subroutines, not functions) causes control to resume at some location other than the statement following the one that performed the call. The alternative locations at which execution resume are passed as arguments to the call.

# **Common Implementations**

Many processors include a return instruction that is the inverse of the one used to perform a call. A return instruction has to reinstate the stack (the most common form used to implement function call and return) to the state it was in prior to the call. This is often simply a matter of resetting the stack pointer to its value prior to the call. The return address may be loaded into a register (and an indirect jump performed) or popped from the stack. (many processors contain a instruction that pops an address off the stack and jumps to it).

Depending on the calling conventions used either the caller or callee will restore any registers whose contents were saved prior to the call. Implementations where the callee restores the registers are likely to translate a return statement into a branch to the end of the function,[339] reducing duplication of the common housekeeping code.

It is unlikely that storage allocated to objects having variably modified types will be treated any differently than storage allocated to objects having other types (because like them, it is allocated on the stack).

1802 A function may have any number of return statements.

# **Commentary**

When the C language was first specified it was not uncommon for languages definitions to specify that a return statement ended the body of a function/procedure/subroutine.

# **C++**

The C++ Standard does not explicitly specify this permission.

# **Other Languages**

Some languages (e.g., Pascal) have no return statement. A function (or procedure/subroutine) returns when the flow of control reaches the end of its body.

# **Coding Guidelines**

Some coding guideline documents specify that function definitions should contain a single return statement. Adhering to such a recommendation may involve using either a goto statement or additional flags (that prevent statements following the return decision point being executed). The cost of using these alternative constructs does not appear to be less than that associated with using multiple return statements.

1803 If a return statement with an expression is executed, the value of the expression is returned to the caller as the value of the function call expression.

# **Commentary**

C specifies that functions return values, not references. Implementations need to act as if temporary storage was used to hold the value being returned by a function. In an assignment statement this temporary object and the object being assigned to do not overlap.

# **C++**

The C++ Standard supports the use of expressions that do not return a value to the caller.

# **Other Languages**

In some languages (e.g., Fortran and Pascal) the last value assigned to an identifier, whose spelling is the same as that of a called function, is the result of a function call. Pascal does not support return statement.