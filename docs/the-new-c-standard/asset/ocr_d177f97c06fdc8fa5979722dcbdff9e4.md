# C++

> *A null pointer constant is an integral constant expression (5.19) rvalue of integer type that evaluates to zero.*

The C++ Standard only supports the use of an integer constant expression with value 0, as a null pointer constant. A program that explicitly uses the pointer cast form need not be conforming C++; it depends on the context in which it occurs. Use of the implementation-provided NULL macro avoids this compatibility problem by leaving it up to the implementation to use the appropriate value.

The C++ Standard specifies the restriction that a null pointer constant can only be created at translation time.

64) Converting an integral constant expression (5.19) with value zero always yields a null pointer (4.10), but converting other expressions that happen to have value zero need not yield a null pointer.

# Other Languages

Many languages use a reserved word, or keyword (`nil` is commonly seen), to represent the concept and value of the null pointer.

# Common Implementations

Many implementations use an execution-time representation of all bits zero as the value of the null pointer constant. Implementations for processors that use a segmented memory architecture have a number of choices for the representation of the null pointer. The Inmos Transputer[632] has a signed address space with zero in the middle and uses the value `0x80000000` as its execution-time representation; the IBM/390 running CICS also used this value. Non-zero values were also used on Prime and Honeywell/Multics.[180]

# Coding Guidelines

Technically there is a distinction between a null pointer constant and a null pointer. In practice implementations rarely make a distinction. It is debatable whether there is a worthwhile benefit in trying to educate developers to distinguish between the two terms.

As the following two points show attempting to choose between using 0 and `(void *)0` involves trading off many costs and benefits:

+   - The literal 0 is usually thought about in arithmetic, rather than pointer, terms. A cognitive switch is needed to think of it as a null pointer constant. Casting the integer constant to pointer to void may remove the need for a cognitive switch, but without a lot of practice (to automate the process) recognizing the token sequence `(void *)0` will need some amount of conscious effort.
+   - When searching source using automated tools (e.g., grep), matches against the literal 0 will not always denote the null pointer constant. Matches against `(void *)0` will always denote the null pointer constant; however, there are alternative character sequences denoting the same quantity (e.g., `(void*)0`).

However, there is a third alternative. The `NULL` macro is defined in a number of standard library headers. Use of this macro has the advantages that the name is suggestive of its purpose; it simplifies searches (although the same sequence of characters can occur in other names) and source remains C++ compatible. It is likely that one of the standard library headers, defining it, has already been `#include`d by a translation unit. If not, the cost of adding a `#include` preprocessor directive is minimal.

> The null pointer constant shall only be represented in the visible form of source code by the NULL macro.

Casting the value of an object having an integer type to a pointer type makes use of undefined behavior. While the null pointer constant is often represented during program execution, by all bits zero, there is no requirement that any particular representation be used.