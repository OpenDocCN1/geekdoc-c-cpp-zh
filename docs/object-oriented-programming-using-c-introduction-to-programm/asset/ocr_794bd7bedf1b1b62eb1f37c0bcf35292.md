acts as the note indicates; when the age variable is displayed, it is the local version that is used.

```
int age = 30;
int main() {
    int age = 45;
    cout << age;
    return 0;
}
```

35 You can use the scope resolution operator with a global variable even if no local variable with the same name exists. However, you are not required to do so

You can use a global variable even when a local variable with the same name exists by using the scope resolution operator (::). Place this operator directly before the variable name to access the global version. Figure 6-14 shows an example of how you can use the scope resolution operator to access a global variable that has the same name as a local variable. Within main(), age refers to the local value, 45. When you use the scope resolution operator, you access :age, which is 30. This situation is analogous to referring to two Sue's in your company as "Sue" and "Sue from Marketing." The scope resolution operator serves to add information to and qualify a global name when the shorter version of that name conflicts with a local name.

```
#include<iostream>
using namespace std;
int age = 30;
int main() {
    int age = 45;
    cout << age;
    cout << ::age;
    return 0;
}
```

# Figure 6-14 Demonstrating the scope resolution operator

Although you can declare global variables in any file, it is almost always considered better form to use local variables rather than global ones. This strategy represents a preliminary example of encapsulation, or data hiding. Think of local variables as being in a capsule, separated Beginning programmers often think it is easier to use global variables rather than local ones because global variables are known to all functions. However, using global variables over local variables is actually disadvantageous for the following reasons:

+   If variables are global in a file and you reuse any functions in a new program, the variables must be redeclared in the new program. They no longer "come along with" the function.