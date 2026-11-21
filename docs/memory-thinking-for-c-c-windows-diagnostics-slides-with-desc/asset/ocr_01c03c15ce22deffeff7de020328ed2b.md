# # Problems with Pointer Owners

+   - Shared ownership after copying a pointer content
+   - Leak: overwriting the previous address without release
+   - Multiple release
+   - Dangling pointers pointing to already released memory
+   - Leak: no release before going out of scope

However, manual pointer usage is prone to multiple errors due to possible shared ownership, crashes due to possible multiple releases, and memory leaks due to dangling pointers and going out of scope.