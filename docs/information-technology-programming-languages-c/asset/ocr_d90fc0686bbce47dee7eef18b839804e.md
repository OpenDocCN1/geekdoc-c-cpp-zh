Here, X is a non-type template parameter of type `int` and Y is a non-type template parameter of the same type as the second template parameter of `A`. — _end example_] — _end note_]

+   5 [Note: Because the name of a template parameter cannot be redeclared within its potential scope (17.6.1), a template parameter's scope is often its potential scope. However, it is still possible for a template parameter name to be hidden; see 17.6.1. — _end note_]

# 6.3.10 Name hiding [basic.scope.hiding]

+   1 A name can be hidden by an explicit declaration of that same name in a nested declarative region or derived class (13.2).

+   2 A class name (12.1) or enumeration name (10.2) can be hidden by the name of a variable, data member, function, or enumerator declared in the same scope. If a class or enumeration name and a variable, data member, function, or enumerator are declared in the same scope (in any order) with the same name, the class or enumeration name is hidden wherever the variable, data member, function, or enumerator name is visible.

+   3 In a member function definition, the declaration of a name at block scope hides the declaration of a member of the class with the same name; see 6.3.7. The declaration of a member in a derived class (Clause 13) hides the declaration of a member of a base class of the same name; see 13.2.

+   4 During the lookup of a name qualified by a namespace name, declarations that would otherwise be made visible by a _using-directive_ can be hidden by declarations with the same name in the namespace containing the _using-directive_; see 6.4.3.2.

+   5 If a name is in scope and is not hidden it is said to be _visible_.

# 6.4 Name lookup [basic.lookup]

+   1 The name lookup rules apply uniformly to all names (including _typedef-names_ (10.1.3), _namespace-names_ (10.3), and _class-names_ (12.1)) wherever the grammar allows such names in the context discussed by a particular rule. Name lookup associates the use of a name with a set of declarations (6.1) of that name. The declarations found by name lookup shall either all declare the same entity or shall all declare functions; in the latter case, the declarations are said to form a set of overloaded functions (16.1). Overload resolution (16.3) takes place after name lookup has succeeded. The access rules (Clause 14) are considered only once name lookup and function overload resolution (if applicable) have succeeded. Only after name lookup, function overload resolution (if applicable) and access checking have succeeded are the attributes introduced by the name's declaration used further in expression processing (Clause 8).

+   2 A name “looked up in the context of an expression” is looked up as an unqualified name in the scope where the expression is found.

+   3 The injected-class-name of a class (Clause 12) is also considered to be a member of that class for the purposes of name hiding and lookup.

+   4 [Note: 6.5 discusses linkage issues. The notions of scope, point of declaration and name hiding are discussed in 6.3. — _end note_]

# 6.4.1 Unqualified name lookup [basic.lookup.unqual]

+   1 In all the cases listed in 6.4.1, the scopes are searched for a declaration in the order listed in each of the respective categories; name lookup ends as soon as a declaration is found for the name. If no declaration is found, the program is ill-formed.

+   2 The declarations from the namespace nominated by a _using-directive_ become visible in a namespace enclosing the _using-directive_; see 10.3.4. For the purpose of the unqualified name lookup rules described in 6.4.1, the declarations from the namespace nominated by the _using-directive_ are considered members of that enclosing namespace.