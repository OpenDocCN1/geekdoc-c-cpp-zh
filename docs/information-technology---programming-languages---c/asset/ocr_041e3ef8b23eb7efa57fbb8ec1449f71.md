Destruction of an object, followed by initialization of its raw storage using the copy constructor, is semantically equivalent to assignment to the original object.

> [Note: This rule states that there shall not be any subtle differences in the semantics of initialization versus assignment. This gives an implementation considerable flexibility in how arrays are initialized. — end note]

> [Example: An implementation is allowed to initialize a valarray by allocating storage using the new operator (which implies a call to the default constructor for each element) and then assigning each element its value. Or the implementation can allocate raw storage and use the copy constructor to initialize each element. — end example]

If the distinction between initialization and assignment is important for a class, or if it fails to satisfy any of the other conditions listed above, the programmer should use vector (23.3.6) instead of valarray for that class; — end note]

+   — If T is a class, it does not overload unary operator&.

+   2 If any operation on T throws an exception the effects are undefined.

+   3 In addition, many member and related functions of valarray<T> can be successfully instantiated and will exhibit well-defined behavior if and only if T satisfies additional requirements specified for each such member or related function.

> 4 [Example: It is valid to instantiate valarray<complex>, but operator>() will not be successfully instantiated for valarray<complex> operands, since complex does not have any ordering operators. — end example]

# 26.3 The floating-point environment

# 26.3.1 Header <cfenv> synopsis

```
namespace std {
 // types
 typedef object type fenv_t;
 typedef integer type fexcept_t;

 // functions
 int feclearexcept(int except);
 int fegetexceptflag(fexcept_t *pflag, int except);
 int feraiseexcept(int except);
 int fesetexceptflag(const fexcept_t *pflag, int except);
 int fetestexcept(int except);

 int fegetround(void);
 int fesetround(int mode);

 int fegetenv(fenv_t *penv);
 int feholdexcept(fenv_t *penv);
 int fesetenv(const fenv_t *penv);
 int feupdateenv(const fenv_t *penv);
}
```

1 The header also defines the macros:

+   FE_ALL_EXCEPT
+   FE_DIVBYZERO
+   FE_INEXACT

§ 26.3.1