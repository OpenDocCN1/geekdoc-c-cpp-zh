| Macro | File inclusion | Conditional compilation |
|---|---|---|
| Definition: macro names are replaced with specified strings before compilation. The replacement process is also called macro replacement<br>Simple macro: #define <macro name> <string><br>Macro with parameters: #define <macro name>(parameter list) <macro body> | Definition: #include directive inserts the specified file at its location so that the file is linked with the current one to form a single source file<br>Format 1: #include <filename><br>Format 2: #include "filename" | Definition: conditional compilation directives instruct the compiler to compile different parts of the program under different conditions in order to produce different executables<br>Format 1: #ifdef #else #endif<br>Format 2: #ifndef #else #endif<br>Format 3: #if #else #endif<br>Format 4: #if #elif #else #endif |

![](bbox=[0.15, 0.65, 0.55, 0.85])

Figure 6.18B: Relations between concepts related to preprocessing.