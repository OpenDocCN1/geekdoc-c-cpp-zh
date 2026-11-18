```
class-virt-specifier:
    final
class-key:
    class
    struct
    union
member-specification:
    member-declaration member-specification_opt
    access-specifier : member-specification_opt
member-declaration:
    attribute-specifier-seq_opt decl-specifier-seq_opt member-declarator-list_opt ;
    function-definition
    using-declaration
    static_assert-declaration
    template-declaration
    deduction-guide
    alias-declaration
    empty-declaration
member-declarator-list:
    member-declarator
    member-declarator-list , member-declarator
member-declarator:
    declarator virt-specifier-seq_opt pure-specifier_opt
    declarator brace-or-equal-initializer_opt
    identifier_opt attribute-specifier-seq_opt : constant-expression
virt-specifier-seq:
    virt-specifier
    virt-specifier-seq virt-specifier
virt-specifier:
    override
    final
pure-specifier:
    = 0
```

# A.9 Derived classes

[gram.derived]

```
base-clause:
    : base-specifier-list
base-specifier-list:
    base-specifier ... opt
    base-specifier-list , base-specifier ... opt
base-specifier:
    attribute-specifier-seq_opt class-or-decltype
    attribute-specifier-seq_opt virtual access-specifier_opt class-or-decltype
    attribute-specifier-seq_opt access-specifier virtual_opt class-or-decltype
class-or-decltype:
    nested-name-specifier_opt class-name
    nested-name-specifier template simple-template-id
    decltype-specifier
```