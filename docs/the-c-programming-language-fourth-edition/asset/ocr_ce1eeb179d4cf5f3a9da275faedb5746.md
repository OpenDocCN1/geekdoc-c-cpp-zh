```
a+1; // a.operator+(1)
1+a; // ::operator+(X(1),a)
a+1.0; // ::operator+(a,1.0)
}
```

A unary operator, whether prefix or postfix, can be defined by either a non-static member function taking no arguments, or a nonmember function taking one argument. For any prefix unary operator ptg10564057

@@, @aa can be interpreted as either aa.operator@@() or operator@@(aa). If both are defined, overload resolution (§12.3) determines which, if any, interpretation is used. For any postfix unary operator

@@, aa@@ can be interpreted as either aa.operator@@(int) or operator@@(aa,int). This is explained further in §19.2.4. If both are defined, overload resolution (§12.3) determines which, if any, interpretation is used. An operator can be declared only for the syntax defined for it in the grammar (§iso.A).

For example, a user cannot define a unary % or a ternary +. Consider: class X {

```
public: // members (with implicit this pointer):
X* operator&(); // prefix unary & (address of)
X operator&(X); // binary y & (and)
X operator++(int); // postfix increment (see §19.2.4)
X operator&&(X,X); // error : ter nary
X operator/(); // error : unar y /
};
```