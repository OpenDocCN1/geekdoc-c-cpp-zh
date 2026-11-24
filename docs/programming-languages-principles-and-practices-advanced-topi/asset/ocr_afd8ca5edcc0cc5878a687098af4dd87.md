# # 10.7 Case Study: Processing Parameter Modes in TinyAda

Being a parameter study: the roles that an identifier can play in TinyAda. In the role analysis discussed in Section 7.8.2, the use of parameters was subjected to the same restrictions as the use of variables. They could appear in any expression or on the left side of an assignment statement. In Section 9.6, we saw that neither variables nor parameters can appear in static expressions. In the present chapter, we have seen how parameters can be further specified in terms of the roles they play in conveying information to and from procedures. These new roles are called parameter modes, and they allow us to apply a new set of constraints during semantic analysis, to which we now turn.

# ## 10.7.1 The Syntax and Semantics of Parameter Modes

The syntax for declaring TinyAda's parameter modes is specified in the two syntax rules for parameter specifications:

```
parameterSpecification = identifierList ":" mode <type>name
```

```
mode = [ "in" ] [ "in" "out" | "out" ]
```

Parameter modes are marked by the single reserved words in and out, or by these two words in succession, or by no mark at all. The last option is a default, which has the same meaning as in only.

As discussed in Section 10.3.5, a parameter declared with the mode of in is intended for input to a procedure only. As such, it can appear in any expression to be referenced for its value, but it cannot be the target of an assignment statement. Also, an in parameter cannot be passed as an actual parameter to a procedure that is expecting an out or an in out parameter at that position in its formal parameter list. Inversely, an out parameter is intended for output from a procedure only, so it cannot be referenced for its value. Thus, an out parameter can only be the target of an assignment statement, or passed as an actual parameter to a procedure that expects another out parameter in that position in its formal parameter list. Finally, an in out parameter can be used for both input and output in a procedure. Thus, it can appear anywhere in the body of a procedure that a variable can. Table 10.1 summarizes the static semantics of TinyAda's parameter modes.

| Parameter Mode | Role in a Procedure | Semantic Restrictions |
|---|---|---|
| in | Input only | May appear only in expressions, or only in the position of an in parameter when passed as an actual parameter to a procedure. |
| out | Output only | May appear only as the target of an assignment statement, or only in the position of an out parameter when passed as an actual parameter to a procedure. |
| in out | Input and output | May appear anywhere that a variable may appear. |

# ## 10.7.2 Processing Parameter Declarations

To store information about a parameter's mode, the SymbolEntry class is modified to include a mode field, with the possible values SymbolEntry.IN, SymbolEntry.OUT, and SymbolEntry.IN_OUT. The method setMode is also provided to install a parameter mode into a list of parameter identifiers. Armed