and merge each such lookup set $S(f, B_1)$ in turn into $S(f, C)$. 

+   6 The following steps define the result of merging lookup set $S(f, B_1)$ into the intermediate $S(f, C)$: 

+   (6.1) — If each of the subobject members of $S(f, B_1)$ is a base class subobject of at least one of the subobject members of $S(f, C)$, or if $S(f, B_1)$ is empty, $S(f, C)$ is unchanged and the merge is complete. Conversely, if each of the subobject members of $S(f, C)$ is a base class subobject of at least one of the subobject members of $S(f, B_1)$, or if $S(f, C)$ is empty, the new $S(f, C)$ is a copy of $S(f, B_1)$. 

+   (6.2) — Otherwise, if the declaration sets of $S(f, B_1)$ and $S(f, C)$ differ, the merge is ambiguous: the new $S(f, C)$ is a lookup set with an invalid declaration set and the union of the subobject sets. In subsequent merges, an invalid declaration set is considered different from any other. 

+   (6.3) — Otherwise, the new $S(f, C)$ is a lookup set with the shared set of declarations and the union of the subobject sets. 

+   7 The result of name lookup for f in C is the declaration set of $S(f, C)$. If it is an invalid set, the program is ill-formed. [Example: 

```
struct A { int x; };        // S(a,A) = { { A::x }, { A } }
struct B { float x; };      // S(a,B) = { { B::x }, { B } }
struct C: public A, public B { };   // S(a,C) = { invalid, { A on C, B on C } }
struct D: public virtual C { };     // S(a,D) = S(a,C)
struct E: public virtual C { char x; }; // S(a,E) = { { E::x }, { E } }
struct F: public D, public E { };     // S(a,F) = S(a,E)
int main()
{
    F f;
    f.x = 0;            // OK, lookup finds E::x
}

```

$S(x, F)$ is unambiguous because the A and B base class subobjects of D are also base class subobjects of E, so $S(x, D)$ is discarded in the first merge step. — end example] 

+   8 If the name of an overloaded function is unambiguously found, overload resolution (13.3) also takes place before access control. Ambiguities can often be resolved by qualifying a name with its class name. [Example: 

```
struct f A {
    int f();
};
struct B {
    int f();
};
struct C : A, B {
    int f() { return A::f() + B::f(); }
};
— end example]

```

+   9 [Note: A static member, a nested type or an enumerator defined in a base class T can unambiguously be found even if an object has more than one base class subobject of type T. Two base class subobjects share the non-static member subobjects of their common virtual base classes. — end note] [Example: 

```
struct V {
    int v;
};
struct A {
    int a;
    static int s;
    enum { e };
};

```