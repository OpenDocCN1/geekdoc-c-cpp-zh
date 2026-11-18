things that can be done with such a class. The non-static data members and member functions of the direct base class cannot be referred to in the scope of the derived class. However, the static members, enumerations and types can be unambiguously referred to. — end note ] [Example:

```
class X { /* ... * / };
class Y : public X, public X { /* ... * / }; // ill-formed
```

```
class L { public: int next; /* ... * / };
class A : public L { /* ... * / };
class B : public L { /* ... * / };
class C : public A, public B { void f(); /* ... * / }; // well-formed
class D : public A, public L { void f(); /* ... * / }; // well-formed
```

— end example ]

4 A base class specifier that does not contain the keyword virtual, specifies a non-virtual base class. A base class specifier that contains the keyword virtual, specifies a virtual base class. For each distinct occurrence of a non-virtual base class in the class lattice of the most derived class, the most derived object (1.8) shall contain a corresponding distinct base class subobject of that type. For each distinct base class that is specified virtual, the most derived object shall contain a single base class subobject of that type. [Example: for an object of class type C, each distinct occurrence of a (non-virtual) base class L in the class lattice of C corresponds one-to-one with a distinct L subobject within the object of type C. Given the class C defined above, an object of class C will have two subobjects of class L as shown below.

![](bbox=[0.425, 0.465, 0.575, 0.565])

# Figure 3 — Non-virtual base

5 In such lattices, explicit qualification can be used to specify which subobject is meant. The body of function C::f could refer to the member next of each L subobject:

```
void C::f() { A::next = B::next; } // well-formed
```

Without the A:: or B:: qualifiers, the definition of C::f above would be ill-formed because of ambiguity (10.2).

6 For another example,

```
class V { /* ... * / };
class A : virtual public V { /* ... * / };
class B : virtual public V { /* ... * / };
class C : public A, public B { /* ... * / };
```

for an object c of class type C, a single subobject of type V is shared by every base subobject of c that has a virtual base class of type V. Given the class C defined above, an object of class C will have one subobject of class V, as shown below.

7 A class can have both virtual and non-virtual base classes of a given type.

§ 10.1