```
}
void g()
{
    BD::a++;      // OK: S is {A::a,A::a}
}
— end example ] — end note ]
```

+   5 [Example: Because each referenced namespace is searched at most once, the following is well-defined:
+   ```cpp
+   namespace B {
+       int b;
+   }
+   namespace A {
+       using namespace B;
+       int a;
+   }
+   namespace B {
+       using namespace A;
+   }
+   void f()
+   {
+       A::a++;      // OK: a declared directly in A, S is {A::a}
+       B::a++;      // OK: both A and B searched (once), S is {A::a}
+       A::b++;      // OK: both A and B searched (once), S is {B::b}
+       B::b++;      // OK: b declared directly in B, S is {B::b}
+   }
+   — end example ]

+   6 During the lookup of a qualified namespace member name, if the lookup finds more than one declaration of the member, and if one declaration introduces a class name or enumeration name and the other declarations either introduce the same variable, the same enumerator or a set of functions, the non-type name hides the class or enumeration name if and only if the declarations are from the same namespace; otherwise (the declarations are from different namespaces), the program is ill-formed. [Example:
+   ```cpp
+   namespace A {
+       struct x {
+           int x;
+       };
+       int y;
+   }
+   namespace B {
+       struct y { };
+   }
+   namespace C {
+       using namespace A;
+       using namespace B;
+       int i = C::x;      // OK, A::x (of type int)
+       int j = C::y;      // ambiguous, A::y or B::y
+   }
+   — end example ]