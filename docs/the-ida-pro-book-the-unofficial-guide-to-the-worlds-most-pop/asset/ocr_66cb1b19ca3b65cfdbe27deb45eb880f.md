Note that either method results in the stack pointer pointing to the leftmost argument when the function is called.

# The Standard Calling Convention

*Standard* in this case is a bit of a misnomer as it is a name that Microsoft created for its own calling convention marked by the use of the _stdcall modifier in a function declaration, as shown here:

```
void _stdcall demo_stdcall(int w, int x, int y);
```

In order to avoid any confusion surrounding the word *standard*, we will refer to this calling convention as the *stdcall calling convention for the remainder of the book.*

As with the cdecl calling convention, stdcall requires that function parameters be placed on the program stack in right-to-left order. The difference when using stdcall is that the called function is responsible for clearing the function parameters from the stack when the function has finished. In order for a function to do this, the function must know exactly how many parameters are on the stack. This is possible only for functions that accept a fixed number of parameters. As a result, variable argument functions such as *printf* cannot make use of the stdcall calling convention. The *demo_stdcall function*, for example, expects three integer parameters, occupying a total of 12 bytes on the stack (*3 * sizeof(int)* on a 32-bit architecture). An x86 compiler can use a special form of the RET instruction to simultaneously pop the return address from the top of the stack and add 12 to the stack pointer to clear the function parameters. In the case of *demo_stdcall*, we might see the following instruction used to return to the caller:

```
ret 12 ; return and clear 12 bytes from the stack
```

The primary advantage to the use of stdcall is the elimination of code to clean parameters off the stack following every function call, which results in slightly smaller, slightly faster programs. By convention Microsoft utilizes the *stdcall* convention for all fixed-argument functions exported from shared library (*.DLL*) files. This is an important point to remember if you are attempting to generate function prototypes or binary-compatible replacements for any shared library components.

# The fastcall Convention for x86

A variation on the stdcall convention, the *fastcall* calling convention passes up to two parameters in CPU registers rather than on the program stack. The Microsoft Visual C/C++ and GNU *gcc/g++* (version 3.4 and later) compilers recognize the *fastcall* modifier in function declarations. When *fastcall* is specified, the first two parameters passed to a function will be placed in the *ECX* and *EDX* registers, respectively. Any remaining parameters are placed on the stack in right-to-left order similar to *stdcall*. Also similar to *stdcall*,