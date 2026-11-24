```
Cholesterol Profile
HDL: 39 LDL: 99
Ratio: 0.3939
HDL is too low
LDL is optimal
Ratio of HDL to LDL is good

Cholesterol Profile
HDL: 39 LDL: 129
Ratio: 0.3023
HDL is too low
LDL is near optimal
Ratio of HDL to LDL is good

Cholesterol Profile
HDL: 39 LDL: 159
Ratio: 0.2453
HDL is too low
LDL is borderline high
Ratio of HDL to LDL is not good

Cholesterol Profile
HDL: 39 LDL: 189
Ratio: 0.2063
HDL is too low
LDL is high
Ratio of HDL to LDL is not good

Cholesterol Profile
HDL: 39 LDL: 195
Ratio: 0.2000
HDL is too low
LDL is very high
Ratio of HDL to LDL is not good
```

Stubs and drivers are important tools in a team programming environment. With this approach, the programmers develop the overall design and the interfaces between the modules. Each programmer then designs and codes one or more of the modules and uses drivers and stubs to test the code. When all of the modules have been coded and tested, they are assembled into what should be a working program.

For team programming to succeed, it is essential that all of the module interfaces be defined explicitly and that the coded modules adhere strictly to the specifications for those interfaces. Obviously, global variable references must be carefully avoided in a team-programming situation because it is impossible for each person to know how the rest of the team is using every variable.

# Testing and Debugging Hints

+   1. Make sure that variables used as arguments to a function are declared in the block where the function call is made.
+   2. Carefully define the precondition, postcondition, and parameter list to eliminate side effects. Variables used only in a function should be declared as local variables. Do not use global variables in your programs. (Exception: It is acceptable to reference cin and cout globally.)