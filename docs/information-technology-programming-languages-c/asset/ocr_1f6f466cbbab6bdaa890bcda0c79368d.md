```
union Y { X x; int k; };
void g() {
    Y y = { { 1, 2 } }; // OK, y.x is active union member (12.2)
    int n = y.x.a;
    y.k = 4; // OK: ends lifetime of y.x, y.k is active member of union
    y.x.b = n; // undefined behavior: y.x.b modified outside its lifetime,
    // S(y.x.b) is empty because X's default constructor is deleted,
    // so union member y.x's lifetime does not implicitly start
}
— end example]
```

+   6 [Note: In general, one must use explicit destructor calls and placement new-expression to change the active member of a union. — end note ] [Example: Consider an object u of a union type U having non-static data members m of type M and n of type N. If M has a non-trivial destructor and N has a non-trivial constructor (for instance, if they declare or inherit virtual functions), the active member of u can be safely switched from m to n using the destructor and placement new-expression as follows:
+   u.m.~M();
+   new (&u.n) N;
+   — end example]

# 12.3.1 Anonymous unions [class.union.anon]

+   1 A union of the form
+   union { member-specification } ;
+   is called an anonymous union; it defines an unnamed type and an unnamed object of that type called an anonymous union object. Each member-declaration in the member-specification of an anonymous union shall either define a non-static data member or be a static_assert-declaration. [Note: Nested types, anonymous unions, and functions cannot be declared within an anonymous union. — end note ] The names of the members of an anonymous union shall be distinct from the names of any other entity in the scope in which the anonymous union is declared. For the purpose of name lookup, after the anonymous union definition, the members of the anonymous union are considered to have been defined in the scope in which the anonymous union is declared. [Example:
+   void f() {
+   union { int a; const char* p; };
+   a = 1;
+   p = "Jennifer";
+   }
+   Here a and p are used like ordinary (non-member) variables, but since they are union members they have the same address. — end example]

+   2 Anonymous unions declared in a named namespace or in the global namespace shall be declared static. Anonymous unions declared at block scope shall be declared with any storage class allowed for a block-scope variable, or with no storage class. A storage class is not allowed in a declaration of an anonymous union in a class scope. An anonymous union shall not have private or protected members (Clause 14). An anonymous union shall not have member functions.

+   3 A union for which objects, pointers, or references are declared is not an anonymous union. [Example:
+   void f() {
+   union { int aa; char* p; } obj, *ptr = &obj;
+   aa = 1; // error
+   ptr->aa = 1; // OK
+   }
+   ]