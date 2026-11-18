```
mkstr(x ## y)
"x ## y"
```

In other words, expanding hash_hash produces a new token, consisting of two adjacent sharp signs, but this new token is not the ## operator. — end example]

# 16.3.4 Rescanning and further replacement [cpp.rescan]

+   1 After all parameters in the replacement list have been substituted and # and ## processing has taken place, all placemarker preprocessing tokens are removed. Then the resulting preprocessing token sequence is rescanned, along with all subsequent preprocessing tokens of the source file, for more macro names to replace.

+   2 If the name of the macro being replaced is found during this scan of the replacement list (not including the rest of the source file's preprocessing tokens), it is not replaced. Furthermore, if any nested replacements encounter the name of the macro being replaced, it is not replaced. These nonreplaced macro name preprocessing tokens are no longer available for further replacement even if they are later (re)examined in contexts in which that macro name preprocessing token would otherwise have been replaced.

+   3 The resulting completely macro-replaced preprocessing token sequence is not processed as a preprocessing directive even if it resembles one, but all pragma unary operator expressions within it are then processed as specified in 16.9 below.

# 16.3.5 Scope of macro definitions [cpp.scope]

+   1 A macro definition lasts (independent of block structure) until a corresponding #undef directive is encountered or (if none is encountered) until the end of the translation unit. Macro definitions have no significance after translation phase 4.

+   2 A preprocessing directive of the form
+   # undef identifier new-line
+   causes the specified identifier no longer to be defined as a macro name. It is ignored if the specified identifier is not currently defined as a macro name.

+   3 [Note: The simplest use of this facility is to define a “manifest constant,” as in
+   #define TABSIZE 100
+   int table[TABSIZE];
+   — end note]

+   4 The following defines a function-like macro whose value is the maximum of its arguments. It has the advantages of working for any compatible types of the arguments and of generating in-line code without the overhead of function calling. It has the disadvantages of evaluating one or the other of its arguments a second time (including side effects) and generating more code than a function if invoked several times. It also cannot have its address taken, as it has none.
+   #define max(a, b) ((a) > (b) ? (a) : (b))
+   The parentheses ensure that the arguments and the resulting expression are bound properly.

+   5 To illustrate the rules for redefinition and reexamination, the sequence
+   #define x 3
+   #define f(a) f(* (a))
+   #undef x

§ 16.3.5