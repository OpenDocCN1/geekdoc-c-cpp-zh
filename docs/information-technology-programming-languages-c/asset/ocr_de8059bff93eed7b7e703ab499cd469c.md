# ### 16.3.1.1.1 Call to named function [over.call.func]

1 Of interest in 16.3.1.1.1 are only those function calls in which the _postfix-expression_ ultimately contains a name that denotes one or more functions that might be called. Such a _postfix-expression_, perhaps nested arbitrarily deep in parentheses, has one of the following forms:

```
postfix-expression:
  postfix-expression . id-expression
  postfix-expression -> id-expression
  primary-expression
```

These represent two syntactic subcategories of function calls: qualified function calls and unqualified function calls.

2 In qualified function calls, the name to be resolved is an _id-expression_ and is preceded by an `->` or `.` operator. Since the construct `A->B` is generally equivalent to `(*A).B`, the rest of Clause 16 assumes, without loss of generality, that all member function calls have been normalized to the form that uses an object and the `.` operator. Furthermore Clause 16 assumes that the _postfix-expression_ that is the left operand of the `.` operator has type "cv T" where T denotes a class[125]. Under this assumption, the _id-expression_ in the call is looked up as a member function of T following the rules for looking up names in classes (13.2). The function declarations found by that lookup constitute the set of candidate functions. The argument list is the _expression-list_ in the call augmented by the addition of the left operand of the `.` operator in the normalized member function call as the implied object argument (16.3.1).

3 In unqualified function calls, the name is not qualified by an `->` or `.` operator and has the more general form of a _primary-expression_. The name is looked up in the context of the function call following the normal rules for name lookup in function calls (6.4). The function declarations found by that lookup constitute the set of candidate functions. Because of the rules for name lookup, the set of candidate functions consists (1) entirely of non-member functions or (2) entirely of member functions of some class T. In case (1), the argument list is the same as the _expression-list_ in the call. In case (2), the argument list is the _expression-list_ in the call augmented by the addition of an implied object argument as in a qualified function call. If the keyword `this` (12.2.2.1) is in scope and refers to class T, or a derived class of T, then the implied argument is `(*this)`. If the keyword `this` is not in scope or refers to another class, then a contrived object of type T becomes the implied object argument[126]. If the argument list is augmented by a contrived object and overload resolution selects one of the non-member member functions of T, the call is ill-formed.

# ### 16.3.1.1.2 Call to object of class type [over.call.object]

1 If the _primary-expression_ E in the function call syntax evaluates to a class object of type "cv T", then the set of candidate functions includes at least the function call operators of T. The function call operators of T are obtained by ordinary lookup of the name `operator()` in the context of `(E).operator()`.

2 In addition, for each non-explicit conversion function declared in T of the form

```
operator conversion-type-id () cv-qualifier ref-qualifieropt noexcept-specifieropt attribute-specifier-seqopt ;
```

where _cv-qualifier_ is the same cv-qualification as, or a greater cv-qualification than, cv, and where _conversion-type-id_ denotes the type "pointer to function of (P1,...,Pn) returning R", or the type "reference to pointer to function of (P1,...,Pn) returning R", or the type "reference to function of (P1,...,Pn) returning R", a surrogate call function with the unique name call-function and having the form

```
R call-function ( conversion-type-id F, P1 a1, ..., Pn an ) { return F (a1, ..., an); }
```

is also considered as a candidate function. Similarly, surrogate call functions are added to the set of candidate functions for each non-explicit conversion function declared in a base class of T provided the function is not

125) Note that cv-qualifiers on the type of objects are significant in overload resolution for both glvalue and class prvalue objects.
126) An implied object argument must be contrived to correspond to the implicit object parameter attribute assigned to member functions during overload resolution. It is not used in the call to the selected function. Since the member functions all have the same implicit object parameter, the contrived object will not be the cause to select or reject a function.