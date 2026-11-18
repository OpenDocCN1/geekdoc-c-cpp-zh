and P is a type

$cv_{2,0}$ “pointer to ...” $cv_{2,n-1}$ “pointer to” $cv_{2,n}$ T2,

then the cv-unqualified T1 and T2 are used as the types of A and P respectively for type deduction.

```
[Example:
struct A {
    template <class T> operator T**();
};
A a;
const int * const * const * pl = a;   // T is deduced as int, not const int
— end example]
```

# 17.8.2.4 Deducing template arguments during partial ordering [temp.deduct.partial]

+   1. Template argument deduction is done by comparing certain types associated with the two function templates being compared.
+   
+   2. Two sets of types are used to determine the partial ordering. For each of the templates involved there is the original function type and the transformed function type. [Note: The creation of the transformed type is described in 17.5.6.2. — end note] The deduction process uses the transformed type as the argument template and the original type of the other template as the parameter template. This process is done twice for each type involved in the partial ordering comparison: once using the transformed template-1 as the argument template and template-2 as the parameter template and again using the transformed template-2 as the argument template and template-1 as the parameter template.
+   
+   3. The types used to determine the ordering depend on the context in which the partial ordering is done:
+      (3.1) — In the context of a function call, the types used are those function parameter types for which the function call has arguments.141)
+      (3.2) — In the context of a call to a conversion function, the return types of the conversion function templates are used.
+      (3.3) — In other contexts (17.5.6.2) the function template’s function type is used.
+   
+   4. Each type nominated above from the parameter template and the corresponding type from the argument template are used as the types of P and A. If a particular P contains no template-parameters that participate in template argument deduction, that P is not used to determine the ordering.
+   
+   5. Before the partial ordering is done, certain transformations are performed on the types used for partial ordering:
+      (5.1) — If P is a reference type, P is replaced by the type referred to.
+      (5.2) — If A is a reference type, A is replaced by the type referred to.
+   
+   6. If both P and A were reference types (before being replaced with the type referred to above), determine which of the two types (if any) is more cv-qualified than the other; otherwise the types are considered to be equally cv-qualified for partial ordering purposes. The result of this determination will be used below.
+   
+   7. Remove any top-level cv-qualifiers:
+      (7.1) — If P is a cv-qualified type, P is replaced by the cv-unqualified version of P.
+      (7.2) — If A is a cv-qualified type, A is replaced by the cv-unqualified version of A.
+   
+   8. Using the resulting types P and A, the deduction is then done as described in 17.8.2.5. If P is a function parameter pack, the type A of each remaining parameter type of the argument template is compared with the

141) Default arguments are not considered to be arguments in this context; they only become arguments after a function has been selected.