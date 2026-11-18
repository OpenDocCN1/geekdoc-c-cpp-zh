```
};
// and implicitly captured by m1
};
struct s1 {
  int f;
  void work(int n) {
    int m = m*n;
    int j = 40;
    auto m3 = [this,m] {
      auto m4 = [&,j] { // error: j not captured by m3
        error m = [&,j] { // error: m implicitly captured by m4
          int x = n; // but not captured by m3
          x += m; // OK: m implicitly captured by m4
          x += i; // OK: m explicitly captured by m3
          x += f; // error: i is outside of the reaching scope
          // OK: this captured implicitly by m4
          // and explicitly by m3
        };
      };
    };
  };
};
};
```

— end example]

13 A lambda-expression appearing in a default argument shall not implicitly or explicitly capture any entity. [Example:

```
void f2() {
  int i = 1;
  void g1(int = ([]{ return i; })()); // ill-formed
  void g2(int = ([]{ return 0; })()); // ill-formed
  void g3(int = ([]{ return i; })()); // ill-formed
  void g4(int = ([]{ return 0; })()); // OK
  void g5(int = ([]{ return sizeof i; })()); // OK
}
```

— end example]

14 An entity is captured by copy if it is implicitly captured and the capture-default is = or if it is explicitly captured with a capture that does not include an &. For each entity captured by copy, an unnamed non-static data member is declared in the closure type. The declaration order of these members is unspecified. The type of such a data member is the type of the corresponding captured entity if the entity is not a reference to an object, or the referenced type otherwise. [Note: If the captured entity is a reference to a function, the corresponding data member is also a reference to a function. — end note]

15 An entity is captured by reference if it is implicitly or explicitly captured but not captured by copy. It is unspecified whether additional unnamed non-static data members are declared in the closure type for entities captured by reference.

16 If a lambda-expression m2 captures an entity and that entity is captured by an immediately enclosing lambda-expression m1, then m2's capture is transformed as follows:

+   — if m1 captures the entity by copy, m2 captures the corresponding non-static data member of m1's closure type;

+   — if m1 captures the entity by reference, m2 captures the same entity captured by m1.

# § 5.1.2