must be members – for example, constructors, destructors, and virtual functions (§3.2.3, §17.2.5) – but typically there is a choice. Because member names are local to the class, a function that requires direct access to the representation should be a member unless there is a specific reason for it to be a nonmember.

Consider a class X supplying alternative ways of presenting an operation:

```
class X {
// ...
ptg10564057
X(int);
int m1();
// member
int m2() const;
friend int f1(X&);
// friend, not member
friend int f2(const X&);
friend int f3(X);
};
```

Member functions can be invoked for objects of their class only; no user-defined conversions are applied to the leftmost operand of a . or -> (but see §19.2.3). For example: void g()

```
{
99.m1(); // error : X(99).m1() not tried
```