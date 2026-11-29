# # Name Mangling

Also called *name decoration, name mangling* is the mechanism C++ compilers use to distinguish among overloaded^7 versions of a function. In order to generate unique names for overloaded functions, compilers decorate the function name with additional characters used to encode various pieces of information about the function. Encoded information typically describes the return type of the function, the class to which the function belongs, and the parameter sequence (type and order) required to call the function.

Name mangling is a compiler implementation detail for C++ programs and as such is not part of the C++ language specification. Not unexpectedly, compiler vendors have developed their own, often-incompatible conventions for name mangling. Fortunately, IDA understands the name-mangling conventions employed by Microsoft Visual C++ and GNU g++ as well as a few other compilers. By default, when a mangled name is encountered within a program, IDA displays the demangled equivalent as a comment anywhere the name appears in the disassembly. IDA’s name-demangling options are selected using the dialog shown in Figure 8-15, which is accessed using Options ▸ Demangled Names.

![](bbox=[0.24, 0.34, 0.52, 0.56])

*Figure 8-15: Demangled name display options*

The three principal options control whether demangled names are displayed as comments, whether the names themselves are demangled, or whether no demangling is performed at all. Displaying demangled names as comments results in a display similar to the following:

```
```
.text:00401050 ; protected: __thiscall SubClass::SubClass(void)
❶ text:00401050 ??0SubClass@@IAE@XZ proc near
...
.text:004010DC ❷call ??0SubClass@@IAE@XZ ; SubClass::SubClass(void)
```
```

Likewise, displaying demangled names as names results in the following:

```
```
❶ .text:00401050 protected: __thiscall SubClass::SubClass(void) proc near
...
.text:004010DC ❷call SubClass::SubClass(void)
```
```

where ❶ is representative of the first line of a disassembled function and ❷ is representative of a call to that function.

7. In C++, *function overloading* allows programmers to use the same name for several functions. The only requirement is that each version of an overloaded function must differ from every other version in the sequence and/or quantity of parameter types that the function receives. In other words, each function prototype must be unique.