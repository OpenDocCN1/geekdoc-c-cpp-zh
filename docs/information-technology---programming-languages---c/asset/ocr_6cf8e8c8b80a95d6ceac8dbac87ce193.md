```
```cpp
B&& rrb = x;       // bound directly to the result of operator B
int&& rri2 = X();  // error: lvalue-to-rvalue conversion applied to the
                   // result of operator int&&
— end example]
```
```

Otherwise, a temporary of type “cv1 T1” is created and initialized from the initializer expression using the rules for a non-reference copy-initialization (8.5). The reference is then bound to the temporary. If T1 is reference-related to T2, cv1 shall be the same cv-qualification as, or greater cv-qualification than, cv2. If T1 is reference-related to T2 and the reference is an rvalue reference, the initializer expression shall not be an lvalue. [Example:

```
```cpp
const double& rcd2 = 2;       // rcd2 refers to temporary with value 2.0
double&& rd = 2;            // rrd refers to temporary with value 2.0
const volatile int cv1 = 1;
const int&& r2 = cv1;       // error: type qualifiers dropped
double d2 = 1.0;
double&& rrd2 = d2;         // error: copying lvalue of related type
int i3 = 2;
double&& rrd3 = 13;         // rrd3 refers to temporary with value 2.0
— end example]
```
```

In all cases except the last (i.e., creating and initializing a temporary from the initializer expression), the reference is said to bind directly to the initializer expression.

6 [Note: 12.2 describes the lifetime of temporaries bound to references. — end note]

# 8.5.4 List-initialization [dcl.init.list]

1 List-initialization is initialization of an object or reference from a braced-init-list. Such an initializer is called an initializer-list, and the comma-separated initializer-clauses of the list are called the elements of the initializer list. An initializer list may be empty. List-initialization can occur in direct-initialization or copy-initialization contexts; list-initialization in a direct-initialization context is called direct-list-initialization and list-initialization in a copy-initialization context is called copy-list-initialization. [Note: List-initialization can be used

+   - as the initializer in a variable definition (8.5)
+   - as the initializer in a new expression (5.3.4)
+   - in a return statement (6.6.3)
+   - as a function argument (5.2.2)
+   - as a subscript (5.2.1)
+   - as an argument to a constructor invocation (8.5, 5.2.3)
+   - as an initializer for a non-static data member (9.2)
+   - in a mem-initializer (12.6.2)
+   - on the right-hand side of an assignment (5.17)

[Example: