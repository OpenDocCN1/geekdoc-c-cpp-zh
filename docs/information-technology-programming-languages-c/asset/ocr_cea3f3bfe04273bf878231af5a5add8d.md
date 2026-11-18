```
inclusive-or-expression:
    inclusive-or-expression
    inclusive-or-expression | exclusive-or-expression
logical-and-expression:
    inclusive-or-expression
    logical-and-expression && inclusive-or-expression
logical-or-expression:
    logical-and-expression
    logical-or-expression || logical-and-expression
conditional-expression:
    logical-or-expression
    logical-or-expression ? expression : assignment-expression
throw-expression:
    throw assignment-expression_opt
assignment-expression:
    conditional-expression
    logical-or-expression assignment-operator initializer-clause
    throw-expression
assignment-operator: one of
    = *= /= %= += -= >>= <<= &= ^= |
expression:
    assignment-expression
    expression , assignment-expression
constant-expression:
    conditional-expression
```

# A.5 Statements

```
statement:
    labeled-statement
    attribute-specifier-seq_opt expression-statement
    attribute-specifier-seq_opt compound-statement
    attribute-specifier-seq_opt selection-statement
    attribute-specifier-seq_opt iteration-statement
    attribute-specifier-seq_opt jump-statement
    declaration-statement
    attribute-specifier-seq_opt try-block
init-statement:
    expression-statement
    simple-declaration
condition:
    expression
    attribute-specifier-seq_opt decl-specifier-seq declarator brace-or-equal-initializer
labeled-statement:
    attribute-specifier-seq_opt identifier : statement
    attribute-specifier-seq_opt case constant-expression : statement
    attribute-specifier-seq_opt default : statement
expression-statement:
    expression_opt ;
compound-statement:
    { statement-seq_opt }
```