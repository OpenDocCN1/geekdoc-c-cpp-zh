# ## 9.1 Labeled statement [stmt.label]

1 A statement can be labeled.

```
labeled-statement:
attribute-specifier-seq_opt identifier : statement
attribute-specifier-seq_opt case constant-expression : statement
attribute-specifier-seq_opt default : statement
```

The optional attribute-specifier-seq appertains to the label. An identifier label declares the identifier. The only use of an identifier label is as the target of a goto. The scope of a label is the function in which it appears. Labels shall not be redeclared within a function. A label can be used in a goto statement before its declaration. Labels have their own name space and do not interfere with other identifiers. [Note: A label may have the same name as another declaration in the same scope or a template-parameter from an enclosing scope. Unqualified name lookup (6.4.1) ignores labels. — end note]

2 Case labels and default labels shall occur only in switch statements.

# ## 9.2 Expression statement [stmt.expr]

1 Expression statements have the form
expression-statement:
expression_opt ;

The expression is a discarded-value expression (Clause 8). All side effects from an expression statement are completed before the next statement is executed. An expression statement with the expression missing is called a null statement. [Note: Most statements are expression statements — usually assignments or function calls. A null statement is useful to carry a label just before the } of a compound statement and to supply a null body to an iteration statement such as a while statement (9.5.1). — end note]

# ## 9.3 Compound statement or block [stmt.block]

1 So that several statements can be used where one is expected, the compound statement (also, and equivalently, called "block") is provided.

```
compound-statement:
{ statement-seq_opt }
statement-seq:
statement
statement-seq statement
```

A compound statement defines a block scope (6.3). [Note: A declaration is a statement (9.7). — end note]

# ## 9.4 Selection statements [stmt.select]

1 Selection statements choose one of several flows of control.

```
selection-statement:
if constexpr_opt ( init-statement_opt condition ) statement
if constexpr_opt ( init-statement_opt condition ) statement else statement
switch ( init-statement_opt condition ) statement
```

See 11.3 for the optional attribute-specifier-seq in a condition. [Note: An init-statement ends with a semicolon. — end note] In Clause 9, the term substatement refers to the contained statement or statements that appear in the syntax notation. The substatement in a selection-statement (each substatement, in the else form of the if statement) implicitly defines a block scope (6.3). If the substatement in a selection-statement is a single statement and not a compound-statement, it is as if it was rewritten to be a compound-statement containing the original substatement. [Example:

```
if (x)
int i;
```