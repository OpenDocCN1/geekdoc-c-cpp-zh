In a *template-declaration*, explicit specialization, or explicit instantiation the *init-declarator-list* in the declaration shall contain at most one declarator. When such a declaration is used to declare a class template, no declarator is permitted.

A template name has linkage (6.5). Specializations (explicit or implicit) of a template that has internal linkage are distinct from all specializations in other translation units. A template, a template explicit specialization (17.7.3), and a class template partial specialization shall not have C linkage. Use of a linkage specification other than "C" or "C++" with any of these constructs is conditionally-supported, with implementation-defined semantics. Template definitions shall obey the one-definition rule (6.2). [ *Note*: Default arguments for function templates and for member functions of class templates are considered definitions for the purpose of template instantiation (17.7) and must also obey the one-definition rule. — *end note* ]

A class template shall not have the same name as any other template, class, function, variable, enumeration, enumerator, namespace, or type in the same scope (6.3), except as specified in 17.5.5. Except that a function template can be overloaded either by non-template functions (11.3.5) with the same name or by other function templates with the same name (17.8.3), a template name declared in namespace scope or in class scope shall be unique in that scope.

+   A templated entity is
+   
+   - (6.1) — a template,
+   - (6.2) — an entity defined (6.1) or created (15.2) in a templated entity,
+   - (6.3) — a member of a templated entity,
+   - (6.4) — an enumerator for an enumeration that is a templated entity, or
+   - (6.5) — the closure type of a *lambda-expression* (8.1.5.1) appearing in the declaration of a templated entity.
+   
+   [ *Note*: A local class, a local variable, or a friend function defined in a templated entity is a templated entity. — *end note* ]

A function template, member function of a class template, variable template, or static data member of a class template shall be defined in every translation unit in which it is implicitly instantiated (17.7.1) unless the corresponding specialization is explicitly instantiated (17.7.2) in some translation unit; no diagnostic is required.

# ## 17.1 Template parameters

The syntax for *template-parameters* is:

```
template-parameter:
    type-parameter
    parameter-declaration

type-parameter:
    type-parameter-key ...opt identifieropt
    type-parameter-key identifieropt = type-id
    template < template-parameter-list > type-parameter-key ...opt identifieropt
    template < template-parameter-list > type-parameter-key identifieropt = id-expression

type-parameter-key:
    class
    typename
```

> [ Note: The > token following the *template-parameter-list* of a *type-parameter* may be the product of replacing a >> token by two consecutive > tokens (17.2). — end name]

There is no semantic difference between class and typename in a type-parameter-key. typename followed by an unqualified-id names a template type parameter. typename followed by a qualified-id denotes the type in