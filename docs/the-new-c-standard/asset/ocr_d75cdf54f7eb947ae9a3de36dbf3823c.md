# Coding Guidelines

Some coding guideline documents recommend that all `switch` statements contain a `default` label. There does not appear to be an obvious benefit (as defined by these coding guideline subsections, although there may be benefits for other reasons) for such a guideline recommendation. To adhere to the guideline developers simply need to supply a `default` label and an associated null statement. There are a number of situations where adhering to such a guideline recommendation leads to the creation of redundant code (e.g., if all possible values are covered by the `case` labels, either because they handle all values that the controlling expression can take or because execution of the switch statement is conditional on an `if` statement that guarantees the controlling expression is within a known range).

# Usage

In the visible form of the .c files, 72.8% of `switch` statements contain a `default` label.

# 1752 (Any enclosed `switch` statement may have a `default` label or case constant expressions with values that duplicate case constant expressions in the enclosing `switch` statement.)

# Commentary

This specification (semantics in a Constraints clause) clarifies the interpretation to be given to the phrase “in the same `switch` statement” appearing earlier in this Constraints clause.

# Semantics

# 1753 A `switch` statement causes control to jump to, into, or past the statement that is the `switch` body, depending on the value of a controlling expression, and on the presence of a `default` label and the values of any `case` labels on or in the switch body.

# Commentary

This defines the term `switch body`. Developers also use the terminology *body of the switch*.

It is possible to write a `switch` statement as an equivalent sequence of `if` statements. However, experience shows that in some cases the `switch` statement appears to require less significantly less (cognitive) effort to comprehend than a sequence of `if` statements.

# Common Implementations

Many processors include some form of instruction (often called an *indirect jump*) that indexes into a table (commonly known as a *jump table*) to obtain a location to jump to. The extent to which it is considered to be more efficient to use such a instruction, rather than a series of `if` statements, varies between processors (whose behavior varies for the situation where the index is out of range of the jump table) and implementations (the sophistication of the available optimizer). The presence of a `default` label creates additional complications in that all values of the controlling expression, not covered by a `case` label, need to be explicitly handled. Spuler[1300] discusses the general issues.

Some translators implement `switch` statements as a series of `if` statements. Knowledgeable developers know that, in such implementations, placing the most frequently executed `case` labels before the less frequently executed ones can provide a worthwhile performance improvement. Some translators[22,588] provide an option that allows the developer to specify whether a jump table, sequence of `if` statements or some other method should be used.

Optional execution time performance is not the only factor that implementations need to consider. The storage occupied by the jump table sometimes needs to be taken into account. In a simple implementation it is proportional to the difference between the maximum and minimum values appearing in the `case` labels (which may not be considered an efficient use of storage if there are only a few case labels used within this range). A more sophisticated technique than using a series of `if` statements is to create a binary tree of `case` label values and jump addresses. The value of the controlling expression is used to walk this tree to obtain the destination address. Some optimizers split the implementation into a jump table for those `case` label values that are contiguous and a binary tree for the out lying values.