```
void main() {
 string cat1 = "Max", cat2, temp; int length;
 cout << "please enter a name for a cat" << endl;
 cin >> cat2;
 temp = cat1; cat1 = cat2; cat2 = temp; // swap the names of cat1 & cat2
 // One can also treat the string as an array of characters
 length = cat1.size();
 cout << "The length of cat1 is: " << length << endl;
 for (int i = 0; i < length; i++)
 cout << cat1[i];
 cout << endl;
 }
```

Notice that we do not need to use strcpy; instead, we can simply use assignment cat1 = cat2 to copy the notice in cat2 into cat1. Instead of using strlen(cat1) or sizeof cat1, we use cat1.size(), where cat1 is an object, and .size() is a member function of the object. We will discuss more details about class and object in the following chapter. The console output of the program is shown as follows:

![](bbox=[0.32, 0.38, 0.63, 0.45])

# 2.4.4 Constants

Most programming languages allow constants to be declared. However, their implementations depend on the language definition and the compiler technologies.

C/C++ provides three different ways to introduce constants:

+   • **Macro**: As discussed in Section 1.4.2, we can use a macro definition to introduce a constant. The constant will substitute for the name at the preprocessing time. The advantage of a macro constant is its efficiency. A small constant may fit in an immediate-type of machine instruction and thus save a memory access. The disadvantage is that the way a macro is defined is different from the way a variable is declared and initialized (nonorthogonal).
+   • **const qualifier**: A constant is a "variable" that a program cannot modify. The advantage is that the constant is declared and initialized in the same way as a variable is declared and initialized (orthogonal). However, a memory access is needed in order to access the constant (slower). We will discuss this kind of constant in this section.
+   • **Enumeration constant**: We can introduce constants by defining an enumeration type variable. This topic will be discussed in the following section.

The simplest way to introduce constants in C/C++ is to use the qualifier const before the variable declaration.

```
const int min = 5, max = 100, pi = 3.14159265358979;
const char x = 'a', y = 's';
```

Constants increase the readability of programs. For example, the statement
if (x >= min && x <= max) x = x*x*pi;
is easier to understand than the statement