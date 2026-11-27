1.3.2 argument [defns.argument]
(function call expression) expression in the comma-separated list bounded by the parentheses (5.2.2)

1.3.3 argument [defns.argument.macro]
(function-like macro) sequence of preprocessing tokens in the comma-separated list bounded by the parentheses (16.3)

1.3.4 argument [defns.argument.throw]
(throw expression) the operand of throw (5.17)

1.3.5 argument [defns.argument.templ]
(template instantiation) constant-expression, type-id, or id-expression in the comma-separated list bounded by the angle brackets (14.3)

1.3.6 block [defns.block]
a thread of execution that blocks is waiting for some condition (other than for the implementation to execute its execution steps) to be satisfied before it can continue execution past the blocking operation

1.3.7 conditionally-supported [defns.cond.supp]
program construct that an implementation is not required to support
[Note: Each implementation documents all conditionally-supported constructs that it does not support. — end note]

1.3.8 diagnostic message [defns.diagnostic]
message belonging to an implementation-defined subset of the implementation's output messages

1.3.9 dynamic type [defns.dynamic.type]
(glvalue) type of the most derived object (1.8) to which the glvalue refers
[Example: If a pointer (8.3.1) p whose static type is “pointer to class B” is pointing to an object of class D, derived from B (Clause 10), the dynamic type of the expression *p is “D”. References (8.3.2) are treated similarly. — end example]

1.3.10 dynamic type [defns.dynamic.type.prvalue]
(prvalue) static type of the prvalue expression

1.3.11 ill-formed program [defns.ill.formed]
program that is not well-formed (1.3.29)

1.3.12 implementation-defined behavior [defns.impl.defined]
behavior, for a well-formed program construct and correct data, that depends on the implementation and that each implementation documents