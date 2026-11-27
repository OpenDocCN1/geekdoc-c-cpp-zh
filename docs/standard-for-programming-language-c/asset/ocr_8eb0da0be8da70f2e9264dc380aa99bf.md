operators themselves. As described in 13.3.1.2, after a built-in operator is selected by overload resolution the expression is subject to the requirements for the built-in operator given in Clause 5, and therefore to any additional semantic constraints given there. If there is a user-written candidate with the same name and parameter types as a built-in candidate operator function, the built-in operator function is hidden and is not included in the set of candidate functions. — end note]

+   2 In this subclause, the term promoted integral type is used to refer to those integral types which are preserved in integral promotion (4.6) (including e.g. int and long but excluding e.g. char). Similarly, the term promoted arithmetic type refers to floating types plus promoted integral types. [Note: In all cases where a promoted integral type or promoted arithmetic type is required, an operand of enumeration type will be acceptable by way of the integral promotions. — end note]

+   3 In the remainder of this subclause, vq represents either volatile or no cv-qualifier.

+   4 For every pair (T, vq), where T is an arithmetic type other than bool, there exist candidate operator functions of the form
+   
+   ```
+   vq T& operator++(vq T&);
+   T operator++(vq T&, int);
+   ```

+   5 For every pair (T, vq), where T is an arithmetic type other than bool, there exist candidate operator functions of the form
+   
+   ```
+   vq T& operator--(vq T&);
+   T operator--(vq T&, int);
+   ```

+   6 For every pair (T, vq), where T is a cv-qualified or cv-unqualified object type, there exist candidate operator functions of the form
+   
+   ```
+   T*vq& operator++(T*vq&);
+   T*vq& operator--(T*vq&);
+   T* operator++(T*vq&, int);
+   T* operator--(T*vq&, int);
+   ```

+   7 For every cv-qualified or cv-unqualified object type T, there exist candidate operator functions of the form
+   
+   ```
+   T& operator*(T*);
+   ```

+   8 For every function type T that does not have cv-qualifiers or a ref-qualifier, there exist candidate operator functions of the form
+   
+   ```
+   T& operator*(T*);
+   ```

+   9 For every type T there exist candidate operator functions of the form
+   
+   ```
+   T* operator*(T*);
+   ```

+   10 For every promoted arithmetic type T, there exist candidate operator functions of the form
+   
+   ```
+   T operator+(T);
+   T operator-(T);
+   ```

+   11 For every promoted integral type T, there exist candidate operator functions of the form
+   
+   ```
+   T operator~(T);
+   ```

+   12 For every quintuple (C1, C2, T, cv1, cv2), where C2 is a class type, C1 is the same type as C2 or is a derived class of C2, and T is an object type or a function type, there exist candidate operator functions of the form
+   
+   ```
+   cv12 T& operator->*(cv1 C1*, cv2 T C2::*);
+   ```
+   
+   where cv12 is the union of cv1 and cv2. The return type is shown for exposition only; see 5.5 for the determination of the operator's result type.

+   13 For every pair of promoted arithmetic types L and R, there exist candidate operator functions of the form
+   
+   ```
+   LR operator*(L, R);
+   ```