+   [1] Define operators primarily to mimic conventional usage; §18.1.

+   [2] Redefine or prohibit copying if the default is not appropriate for a type; §18.2.2.

+   [3] For large operands, use const reference argument types; §18.2.4.

+   [4] For large results, use a move constructor; §18.2.4.

# 548 Operator Overloading

# Chapter 18

+   [5] Prefer member functions over nonmembers for operations that need access to the representation; §18.3.1.

+   [6] Prefer nonmember functions over members for operations that do not need access to the representation; §18.3.2.

+   [7] Use namespaces to associate helper functions with “their” class; §18.2.5.

+   [8] Use nonmember functions for symmetric operators; §18.3.2.