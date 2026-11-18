+   1 [Example: If a C++ program wants to have a by-element addition of two vectors a and b containing double and put the result into a, it can do:
+   transform(a.begin(), a.end(), b.begin(), a.begin(), plus<double>());
+   end example]
+   2 [Example: To negate every element of a:
+   transform(a.begin(), a.end(), a.begin(), negate<double>());
+   end example]

# 23.14.2 Definitions

+   1 The following definitions apply to this Clause:
+   2 A call signature is the name of a return type followed by a parenthesized comma-separated list of zero or more argument types.
+   3 A callable type is a function object type (23.14) or a pointer to member.
+   4 A callable object is an object of a callable type.
+   5 A call wrapper type is a type that holds a callable object and supports a call operation that forwards to that object.
+   6 A call wrapper is an object of a call wrapper type.
+   7 A target object is the callable object held by a call wrapper.

# 23.14.3 Requirements

Define INVOKE(f, t1, t2, ..., tN) as follows:

+   (1.1) — (t1, *f)(t2, ..., tN) when f is a pointer to a member function of a class T and is_base_of_v<T, decay_t<decltype(t1)>>> is true;
+   (1.2) — (t1.get() .*f)(t2, ..., tN) when f is a pointer to a member function of a class T and decay_t<decltype(t1)> is a specialization of reference_wrapper;
+   (1.3) — ((*t1).*f)(t2, ..., tN) when f is a pointer to a member function of a class T and t1 does not satisfy the previous two items;
+   (1.4) — t1.*f when N == 1 and f is a pointer to data member of a class T and is_base_of_v<T, decay_t<decltype(t1)>>> is true;
+   (1.5) — t1.get() .*f when N == 1 and f is a pointer to data member of a class T and decay_t<decltype(t1)> is a specialization of reference_wrapper;
+   (1.6) — (t1.*f) when N == 1 and f is a pointer to data member of a class T and t1 does not satisfy the previous two items;
+   (1.7) — f(t1, t2, ..., tN) in all other cases.

+   2 Define INVOKE<R>(f, t1, t2, ..., tN) as static_cast<void>(INVOKE(f, t1, t2, ..., tN)) if R is cv void, otherwise INVOKE(f, t1, t2, ..., tN) implicitly converted to R.

3 Every call wrapper (23.14.2) shall be MoveConstructible. A forwarding call wrapper is a call wrapper that can be called with an arbitrary argument list and delivers the arguments to the wrapped callable object as references. This forwarding step shall ensure that value arguments are delivered as rvalue references and lvalue arguments are delivered as lvalue references. A simple call wrapper is a forwarding call wrapper that is CopyConstructible and CopyAssignable and whose copy constructor, move constructor, and assignment operator do not throw exceptions. [Note: In a typical implementation forwarding call wrappers have an overloaded function call operator of the form