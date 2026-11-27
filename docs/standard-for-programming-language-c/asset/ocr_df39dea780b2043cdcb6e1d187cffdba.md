parameters or else all other parameters have default arguments (8.3.6). [ Note: Initializer-list constructors are favored over other constructors in list-initialization (13.3.1.7). Passing an initializer list as the argument to the constructor template template<class T> C(T) of a class C does not create an initializer-list constructor, because an initializer list argument causes the corresponding parameter to be a non-deduced context (14.8.2.1). — end note ] The template std::initializer_list is not predefined; if the header <initializer_list> is not included prior to a use of std::initializer_list — even an implicit use in which the type is not named (7.1.7.4) — the program is ill-formed.

# 3 List-initialization of an object or reference of type T is defined as follows:

+   (3.1) — If T is an aggregate class and the initializer list has a single element of type cv U, where U is T or a class derived from T, the object is initialized from that element (by copy-initialization for copy-list-initialization, or by direct-initialization for direct-list-initialization).

+   (3.2) — Otherwise, if T is a character array and the initializer list has a single element that is an appropriately-typed string literal (8.6.2), initialization is performed as described in that section.

+   (3.3) — Otherwise, if T is an aggregate, aggregate initialization is performed (8.6.1).
+   
+   [ Example:
+   double ad[] = { 1, 2.0 };		// OK
+   int a1[] = { 1, 2.0 };		// error: narrowing
+   
+   struct S2 {
+       int n1;
+       double m2, m3;
+   };
+   S2 s21 = { 1, 2, 3.0 };		// OK
+   S2 s22 { 1.0, 2, 3 };		// error: narrowing
+   S2 s23 { };			// OK: default to 0,0,0
+   — end example ]

+   (3.4) — Otherwise, if the initializer list has no elements and T is a class type with a default constructor, the object is value-initialized.

+   (3.5) — Otherwise, if T is a specialization of std::initializer_list<E>, the object is constructed as described below.

+   (3.6) — Otherwise, if T is a class type, constructors are considered. The applicable constructors are enumerated and the best one is chosen through overload resolution (13.3, 13.3.1.7). If a narrowing conversion (see below) is required to convert any of the arguments, the program is ill-formed.
+   
+   [ Example:
+   struct S {
+       S(std::initializer_list<double>);	// #1
+       S(std::initializer_list<int>);	// #2
+       S();					// #3
+       // ...
+   };
+   S s1 = { 1.0, 2.0, 3.0 };	// invoke #1
+   S s2 = { 1, 2, 3 };		// invoke #2
+   S s3 = { };			// invoke #3
+   — end example ]

```
[ Example:
struct Map {
    Map(std::initializer_list<std::pair<std::string,int>>);
};
```