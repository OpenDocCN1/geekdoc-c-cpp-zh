```
access-specifier:
 private
 protected
 public
```

# A.10 Special member functions [gram.special]

```
conversion-function-id:
 operator conversion-type-id
conversion-type-id:
 type-specifier-seq conversion-declarator_opt
conversion-declarator:
 ptr-operator conversion-declarator_opt
ctor-initializer:
 : mem-initializer-list
mem-initializer-list:
 mem-initializer ..._opt
 mem-initializer-list , mem-initializer ..._opt
mem-initializer:
 mem-initializer-id ( expression-list_opt )
 mem-initializer-id braced-init-list
mem-initializer-id:
 class-or-decltype
 identifier
```

# A.11 Overloading [gram.over]

```
operator-function-id:
 operator operator
operator: one of
 new delete new[] delete[]
 + - * / %
 ! = < > += -- == ** /= %=
 ~ &= |= <<= >>= <<= >>=
 <-> () []
--
 ,
 ->* ->
literal-operator-id:
 operator string-literal identifier
 operator user-defined-string-literal
```

# A.12 Templates [gram.temp]

```
template-declaration:
 template < template-parameter-list > declaration
template-parameter-list:
 template-parameter
 template-parameter-list , template-parameter
template-parameter:
 type-parameter
 parameter-declaration
```