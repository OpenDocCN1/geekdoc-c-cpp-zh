

```cpp
int main() {
  f(1, a); // OK, deduction fails for #1 because there is no conversion from int to void*
}
```
— end example]

## 17.8.2.2 Deducing template arguments taking the address of a function template [temp.deduct.funcaddr]

- 1 Template arguments can be deduced from the type specified when taking the address of an overloaded function (16.4). The function template's function type and the specified type are used as the types of P and A, and the deduction is done as described in 17.8.2.5.

- 2 A placeholder type (10.1.7.4) in the return type of a function template is a non-deduced context. If template argument deduction succeeds for such a function, the return type is determined from instantiation of the function body.

## 17.8.2.3 Deducing conversion function template arguments [temp.deduct.conv]

- 1 Template argument deduction is done by comparing the return type of the conversion function template (call it P) with the type that is required as the result of the conversion (call it A; see 11.6, 16.3.1.5, and 16.3.1.6 for the determination of that type) as described in 17.8.2.5.

- 2 If P is a reference type, the type referred to by P is used in place of P for type deduction and for any further references to or transformations of P in the remainder of this section.

- 3 If A is not a reference type:
  - (3.1) If P is an array type, the pointer type produced by the array-to-pointer standard conversion (7.2) is used in place of P for type deduction; otherwise,
  - (3.2) If P is a function type, the pointer type produced by the function-to-pointer standard conversion (7.3) is used in place of P for type deduction; otherwise,
  - (3.3) If P is a cv-qualified type, the top-level cv-qualifiers of P's type are ignored for type deduction.

- 4 If A is a cv-qualified type, the top-level cv-qualifiers of A's type are ignored for type deduction. If A is a reference type, the type referred to by A is used for type deduction.

- 5 In general, the deduction process attempts to find template argument values that will make the deduced A identical to A. However, there are four cases that allow a difference:
  - (5.1) If the original A is a reference type, A can be more cv-qualified than the deduced A (i.e., the type referred to by the reference)
  - (5.2) If the original A is a function pointer type, A can be “pointer to function” even if the deduced A is “pointer to noexcept function”.
  - (5.3) If the original A is a pointer to member function type, A can be “pointer to member of type function” even if the deduced A is “pointer to member of type noexcept function”.
  - (5.4) The deduced A can be another pointer or pointer to member type that can be converted to A via a qualification conversion.

- 6 These alternatives are considered only if type deduction would otherwise fail. If they yield more than one possible deduced A, the type deduction fails.

- 7 When the deduction process requires a qualification conversion for a pointer or pointer to member type as described above, the following process is used to determine the deduced template argument values: If A is a type cv1,0 “pointer to ...” cv1,n-1 “pointer to” cv1,n T1 and P is a type $cv_{2,0}$ “pointer to ...” $cv_{2,n-1}$ “pointer to” $cv_{2,n}$ T2, then the cv-unqualified T1 and T2 are used as the types of A and P respectively for type deduction.

[Example:
```cpp
struct A {
    template <class T> operator T**();
};
A a;
const int * const * const * pl = a;   // T is deduced as int, not const int
```
— end example]

## 17.8.2.4 Deducing template arguments during partial ordering [temp.deduct.partial]

- 1 Template argument deduction is done by comparing certain types associated with the two function templates being compared.

- 2 Two sets of types are used to determine the partial ordering. For each of the templates involved there is the original function type and the transformed function type. [Note: The creation of the transformed type is described in 17.5.6.2. — end note] The deduction process uses the transformed type as the argument template and the original type of the other template as the parameter template. This process is done twice for each type involved in the partial ordering comparison: once using the transformed template-1 as the argument template and template-2 as the parameter template and again using the transformed template-2 as the argument template and template-1 as the parameter template.

- 3 The types used to determine the ordering depend on the context in which the partial ordering is done:
  - (3.1) In the context of a function call, the types used are those function parameter types for which the function call has arguments.141)
  - (3.2) In the context of a call to a conversion function, the return types of the conversion function templates are used.
  - (3.3) In other contexts (17.5.6.2) the function template’s function type is used.

- 4 Each type nominated above from the parameter template and the corresponding type from the argument template are used as the types of P and A. If a particular P contains no template-parameters that participate in template argument deduction, that P is not used to determine the ordering.

- 5 Before the partial ordering is done, certain transformations are performed on the types used for partial ordering:
  - (5.1) If P is a reference type, P is replaced by the type referred to.
  - (5.2) If A is a reference type, A is replaced by the type referred to.

- 6 If both P and A were reference types (before being replaced with the type referred to above), determine which of the two types (if any) is more cv-qualified than the other; otherwise the types are considered to be equally cv-qualified for partial ordering purposes. The result of this determination will be used below.

- 7 Remove any top-level cv-qualifiers:
  - (7.1) If P is a cv-qualified type, P is replaced by the cv-unqualified version of P.
  - (7.2) If A is a cv-qualified type, A is replaced by the cv-unqualified version of A.

- 8 Using the resulting types P and A, the deduction is then done as described in 17.8.2.5. If P is a function parameter pack, the type A of each remaining parameter type of the argument template is compared with the type P of the declarator-id of the function parameter pack. Each comparison deduces template arguments for subsequent positions in the template parameter packs expanded by the function parameter pack. Similarly, if A was transformed from a function parameter pack, it is compared with each remaining parameter type of the parameter template. If deduction succeeds for a given type, the type from the argument template is considered to be at least as specialized as the type from the parameter template. [Example:

```cpp
template<class...> struct Args;
template<class T1, class... Args> void f(T1 a1, Args... args); // #1
template<class T1, class T2>      void f(T1 a1, T2 a2);        // #2
```

```cpp
f();        // calls #1
f(1, 2, 3); // calls #2
f(1, 2);    // calls #3; non-variadic template #3 is more specialized
            // than the variadic templates #1 and #8
```
— end example]

- 9 If, for a given type, deduction succeeds in both directions (i.e., the types are identical after the transformations above, and both P and A were reference types (before being replaced with the type referred to above):
  - (9.1) if the type from the argument template was an lvalue reference and the type from the parameter template was not, the parameter type is not considered to be at least as specialized as the argument type; otherwise,
  - (9.2) if the type from the argument template is more cv-qualified than the type from the parameter template (as described above), the parameter type is not considered to be at least as specialized as the argument type.

- 10 Function template F is at least as specialized as function template G if, for each pair of types used to determine the ordering, the type from F is at least as specialized as the type from G. F is more specialized than G if F is at least as specialized as G and G is not at least as specialized as F.

- 11 If, after considering the above, function template F is at least as specialized as function template G and vice-versa, and if G has a trailing parameter pack for which F does not have a corresponding parameter, and if F does not have a trailing parameter pack, then F is more specialized than G.

- 12 In most cases, deduction fails if not all template parameters have values, but for partial ordering purposes a template parameter may remain without a value provided it is not used in the types being used for partial ordering. [Note: A template parameter used in a non-deduced context is considered used. — end note] [Example:

```cpp
template<class T> T f(int);           // #1
template<class T, class U> T f(U);    // #2
void g() {
  f<int>(1);    // calls #1
}
```
— end example]

- 13 [Note: Partial ordering of function templates containing template parameter packs is independent of the number of deduced arguments for those template parameter packs. — end note] [Example:

```cpp
template<class ...> struct Tuple { };
template<class ... Types> void g(TupleTypes ...>);   // #1
template<class T1, class ... Types> void g(Tuple<T1, Types ...>); // #2
template<class T1, class ... Types> void g(Tuple<T1, Types& ...>); // #3
```

```cpp
g(Tuple<>());        // calls #1
g(Tuple<int, float>());  // calls #2
g(Tuple<int, float&>()); // calls #3
```
