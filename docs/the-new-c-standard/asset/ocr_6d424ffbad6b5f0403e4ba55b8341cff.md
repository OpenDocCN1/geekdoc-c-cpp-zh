# Commentary

The ISO/IEC 2382-II Standard deals with mathematical and logical operations but is not referenced by the C Standard. It is not known if there are any incompatibilities between this document and ISO 31-11.

# 3.1

# access
(execution-time action) to read or modify the value of an object



# Commentary

While the behavior for most kinds of access are simple and easy to deduce, this innocent looking definition hides several dark corners. For instance, does an expression that multiplies an object by 1 modify that object? Yes. Does accessing a bit-field that shares a storage unit with another bit-field also cause an access to that other bit-field? WG14 are looking into creating a more rigorous specification of what it means to access an object. A Technical Report may be published in due course (it will take at least two years). At the time of this writing WG14 has decided to wait until the various dark corners have been more fully investigated and the issues resolved and documented before making a decision on the form of publication.

The term reference is also applied to objects. The distinction between the two terms is that programs reference objects but access their values. An unevaluated expression may contain references to objects, but it never accesses them. The term designate an object is used in the standard. This term can involve a reference, an access, or both, or neither. In the following:

```
```
1 int *p = 0;
2 (*&*p);
```
```

the lvalue (*&*p) both accesses and references an object, namely the pointer object p, but it does not designate any object. The term designate also focuses attention on a particular object under discussion. For instance, in the expression a[n] there are the references a, n, and a[n]; the expression may or may not access any or all of a, n, and a[n]. But the discussion is likely to refer to the object designated by a[n], not its component parts.

# C++

In C++ the term access is used primarily in the sense of accessibility; that is, the semantic rules dealing with when identifiers declared in different classes and namespaces can be referred to. The C++ Standard has a complete clause (Clause 11, Member access control) dealing with this issue. While the C++ Standard also uses access in the C sense (e.g., in 1.8p1), this is not the primary usage.

# Common Implementations

Many of these corner cases involve potential optimizations that translator vendors might like to perform. Some translators containing nontrivial optimizers provide options, selectable by developers, that control the degree to which optimizations are attempted. Optimizations that can change the behavior of a construct (from one choice of undefined, or unspecified behavior to another one) are usually only enabled at the higher, try harder levels of optimization.

# Example

In the following:

```
```
1 int f(int param)
2 {
3   struct {  volatile unsigned int meml:2;
4                 unsigned int mem2:4;
5         volatile unsigned int mem3:6;
6                 unsigned int mem4:1;
7   } mmap;
```
```