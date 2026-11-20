# References Versus Pointers

+   - references and pointers similar in that both can be used to refer to some other entity (e.g., object or function)
+   - two key differences between references and pointers:
+       1. reference must refer to something, while pointer can have null value (`nullptr`)
+       2. references cannot be rebound, while pointers can be changed to point to different entity
+   - references have cleaner syntax than pointers, since pointers must be dereferenced upon each use (and dereference operations tend to clutter code)
+   - use of pointers often implies need for memory management (i.e., memory allocation, deallocation, etc.), and memory management can introduce numerous kinds of bugs when done incorrectly
+   - often faced with decision of using pointer or reference in code
+   - generally advisable to prefer use of references over use of pointers unless compelling reason to do otherwise, such as:
+       - must be able to handle case of referring to nothing
+       - must be able to change entity being referred to