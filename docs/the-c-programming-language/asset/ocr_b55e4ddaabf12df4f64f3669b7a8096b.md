# 19.5 Advice

+   [1] Use `operator[]` for subscripting and for selection based on a single value; §19.2.1.

+   [2] Use `operator()` for call semantics, for subscripting, and for selection based on multiple values; §19.2.2.

+   [3] Use `operator->()` to deference “smart pointers”; §19.2.3.

+   [4] Prefer prefix ++ over suffix ++; §19.2.4.

+   [5] Define the global `operator new()` and `operator delete()` only if you really have to; §19.2.5.

+   [6] Define member `operator new()` and member `operator delete()` to control allocation and de-allocation of objects of a specific class or hierarchy of classes; §19.2.5.

+   [7] Use user-defined literals to mimic conventional notation; §19.2.6.

+   [8] Place literal operators in separate namespaces to allow selective use; §19.2.6.

+   [9] For nonspecialized uses, prefer the standard `string` (Chapter 36) to the result of your own exercises; §19.3.

+   [10] Use a friend function if you need a nonmember function to have access to the representation of a class (e.g., to improve notation or to access the representation of two classes); §19.4.

+   [11] Prefer member functions to friend functions for granting access to the implementation of a class; §19.4.2.