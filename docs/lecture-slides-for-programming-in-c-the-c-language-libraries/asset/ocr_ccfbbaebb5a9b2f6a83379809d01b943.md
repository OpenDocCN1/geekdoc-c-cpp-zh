# Inline Functions

+   in general programming sense, **inline function** is function for which compiler copies code from function definition directly into code of calling function rather than creating separate set of instructions in memory

+   since code copied directly into calling function, no need to transfer control to separate piece of code and back again to caller, *eliminating performance overhead* of function call

+   inline typically used for *very short functions* (where overhead of calling function is large relative to cost of executing code within function itself)

+   can request function be made inline by including **inline** qualifier along with function return type (but compiler may ignore request)

+   inline function must be defined in each translation unit in which function is used and all definitions must be identical; this is exception to one-definition rule

+   example:
+   
+   ```cpp
+   inline bool isEven(int x) {
+       return x % 2 == 0;
+   }
+   ```