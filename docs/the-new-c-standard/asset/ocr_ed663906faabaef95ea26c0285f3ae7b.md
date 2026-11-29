code).

+   • Using a floating frame pointer, arranging the ordering of objects in storage to maximize the likelihood that adjacent accesses in the generated code will be adjacent-locations in storage (so that an increment/decrement will create an address ready for the next access).[382]

+   • Using algebraic transformations on expression trees to obtain the least cost of access sequence.[1163]

+   • Genetic algorithms have been proposed[855] as a general solution to the problem. (They are capable of adapting to the different numbers of addressing registers and the different autoincrement ranges available on different processors.)

Another technique is for translators to make use of the characteristics of the applications written for these processors; for instance, recursion is almost unknown, and allocating fixed-storage locations for local objects is often feasible. By building a call graph at link-time, linkers can deduce dependencies between calls and overlap storage for objects, defined in functions, whose functions are not simultaneously active.

The functional programming style of implementing algorithms creates a particular kind of function-call optimization[98] known as tail calls. Here the last statement executed in a function is a call to another function (a call to the same function is known as tail recursion). Such a recursive call can be replaced by a branch instruction to the start of the function that contains it. This tail recursion optimization idea can be extended to handle calls to other functions, as long as they occur as the last statement executed in a function. A call to another function can be replaced by a branch instruction (it may also be necessary to adjust the stack allocation for the amount of local storage). This optimization saves the creation of a new stack frame by reusing the existing one and can be worthwhile in target environments that have limited storage capacity.

Maintaining a general-purpose stack is an overhead that is not needed for some applications. Vendors of processors designed for use in freestanding environments have come up with a number of alternatives. For instance, the Microchip PIC 18CXX2 processor[946] call instruction pushes the return address onto a dedicated, 31-entry stack. Once this stack is full, the setting of the STVREN (stack overflow reset enable) flag determines the behavior: the processor will either reset or the current top of stack is overwritten with the latest return address. The STKFUL bit will have been set after entry 31 is used, allowing software to detect the pending problem.

One of the methods used by software viruses to gain control of a program is to overwrite a function’s stack frame, for instance, changing the return address to point to malicious code that has been copied into some area of storage. A number of techniques to prevent such attacks have been proposed.[297,452,1497]

There is often a significant difference in performance overhead between function calls that involve system calls (i.e., calls into the host operating system, such as fread, and fwrite) and other calls (a factor of 20 has been reported[1156]). Merging multiple system calls into a single call can produce performance improvements.[1136]

# Coding Guidelines

An occurrence of the () operator is likely to cause the reader to make at least one cognitive task switch. In some cases (e.g., a call to one of the trigonometric functions) readers may be able to immediately associate a return value with the call and its argument. In more complex cases, readers may have to put some thought into how the arguments passed will affect the return result. They may also need to take into account the fact that the call causes the values of some objects to be modified. There is nothing that can be done at the point of call to reduce the cognitive effort needed for these tasks.

The conditional if (f) is sometimes written when if (f()) had been intended. However, this usage is a fault and these coding guidelines are not intended to recommend against the use of constructs that are obviously faults.

The nesting of function calls (i.e., the result of one function call being used as the argument to another function call) raises a comprehension issue. In (which uses function-like macros to reduce the volume of code):