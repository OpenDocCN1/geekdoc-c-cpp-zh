We can summarize the qualities of functional programming languages and functional programs as follows:

+   1. All procedures are functions and clearly distinguish incoming values (parameters) from outgoing values (results).
+   2. In pure functional programming, there are no assignments. Once a variable is bound to a value, it behaves like a constant.
+   3. In pure functional programming, there are no loops. Instead, loops are replaced by recursive calls.
+   4. The value of a function depends only on the value of its parameters and not on the order of evaluation or the execution path that led to the call.
+   5. Functions are first-class data values.

# ## 3.2 Scheme: A Dialect of Lisp

In the late 1950s and early 1960s, a team at MIT led by John McCarthy developed the first language that contained many of the features of modern functional languages. Based on ideas from mathematics, in particular the lambda calculus of Alonzo Church, it was called Lisp (for LISt Processing) because its basic data structure is a list. Lisp, which first existed as an interpreter on an IBM 704, incorporated a number of features that, strictly speaking, are not aspects of functional programming per se, but that were closely associated with functional languages because of the enormous influence of Lisp. These include:

+   1. The uniform representation of programs and data using a single general data structure—the list.
+   2. The definition of the language using an interpreter written in the language itself—called a **metacircular interpreter**.
+   3. The automatic management of all memory by the runtime system.

Unfortunately, no single standard evolved for the Lisp language, and many different Lisp systems have been created over the years. The original version of Lisp and many of its successors lacked a uniform treatment of functions as first-class data values. Also, they used dynamic scoping for nonlocal references. However, two dialects of Lisp that use static scoping and give a more uniform treatment of functions have become standard. The first, Common Lisp, was developed by a committee in the early 1980s. The second, Scheme, was developed by a group at MIT in the mid-1970s. In the following discussion, we use the definition of the Scheme dialect of Lisp given in Abelson et al. [1998], which is the current standard at the time of this writing.

# ## 3.2.1 The Elements of Scheme

All programs and data in Scheme are considered expressions. There are two types of expressions: atoms and parenthesized sequences of expressions. Atoms are like the literal constants and identifiers of an imperative language; they include numbers, characters, strings, names, functions, and a few other constructs we will not mention here. A parenthesized expression is simply a sequence of zero or