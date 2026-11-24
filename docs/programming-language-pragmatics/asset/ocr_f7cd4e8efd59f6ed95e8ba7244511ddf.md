```
E -> E + T
E -> E - T
E -> T
T -> T * F
T -> T / F
T -> F
F -> - F
F -> ( E )
F -> const
```

This grammar will generate all properly formed constant expressions over the basic arithmetic operators, but it says nothing about their meaning. To tie these expressions to mathematical concepts (as opposed to, say, floor tile patterns or dance steps), we need additional notation. The most common is based on _attributes_. In our expression grammar, we can associate a val attribute with each _E_, _T_, and _F_, and const in the grammar. The intent is that for any symbol _S_, _S_.val will be the meaning, as an arithmetic value, of the token string derived from _S_. We assume that the val of a const is provided to us by the scanner. We must then invent a set of rules for each production, to specify how the vals of different symbols are related. The resulting attribute grammar (AG) is shown in Figure 4.1.

# **EXAMPLE 4.4**
Bottom-up AG for
constant expressions

In this simple grammar, every production has a single rule. We shall see more complicated grammars later, in which productions can have several rules. The rules come in two forms. Those in productions 3, 6, 8, and 9 are known as _copy rules_; they specify that one attribute should be a copy of another. The other rules invoke _semantic functions_ (sum, quotient, additive.inverse, etc.). In this example, the semantic functions are all familiar arithmetic operations. In general, they can be arbitrarily complex functions specified by the language designer. Each semantic function takes an arbitrary number of arguments (each of which must be an attribute of a symbol in the current production—no global variables are allowed), and each computes a single result, which must likewise be assigned into an attribute of the symbol in the current production. When more than one symbol of a production has the same name, subscripts are used to distinguish them. These subscripts are solely for the benefit of the semantic functions; they are not part of the context-free grammar itself.

In a strict definition of attribute grammars, copy rules and semantic function calls are the only two kinds of permissible rules. In our examples we use a symbol to introduce each code fragment corresponding to a single rule. In practice, it is common to allow rules to consist of small fragments of code in some well-defined notation (e.g., the language in which a compiler is being written), so that simple semantic functions can be written out “in-line.” In this relaxed notation, the rule for the first production in Figure 4.1 might simply be E<sub>1</sub>.val := E<sub>2</sub>.val + Tval. As another example, suppose we wanted to count the elements of a comma-separated list:

# **EXAMPLE 4.5**
Top-down AG to count the
elements of a list