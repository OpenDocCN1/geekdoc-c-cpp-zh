This chapter builds on the discussion of PL/SQL architecture in Chapter 1 and PL/SQL basics in Chapter 3. It explains scalar and composite variables and how you assign values to these variable types.

The chapter is divided into two sections:

+   - Lexical units
+   - Variable and data types

Lexical units are the bricks and mortar that let you build programs. The next two sections cover these fundamentals.

# Lexical Units

Lexical units are the building blocks in programming languages. They enable you to build PL/SQL programs. You develop lexical units by combining valid characters and symbols. Lexical units can be delimiters, identifiers, literals, or comments. Delimiters act like the mortar because they provide semantic elements like operators or string literal delimiters. Identifiers are bricks because they include reserved words and keywords as well as both subroutine and variable names. Literals are a convenient way for you to introduce string and numeric constants into your programs. Comments aren’t bricks or mortar, but they’re important because they help you (or some other future developer) see what you’re doing.

# Delimiters

Lexical delimiters are symbols or symbol sets. They can act as delimiters or provide other functions in programming languages. Other functions provided by lexical delimiters are assignment, concatenation, comparison, math, and statement controls.

The most common example of a delimiter is the character string delimiter. In PL/SQL, you delimit string literals by using a set of single quotes (’ ’). Table 4-1 covers the full set of delimiters and provides some examples of how to use delimiters in the language. The examples include coding techniques and concepts explained in more detail later in this book.

| Symbol | Type | Description |
| :--- | :--- | :--- |
| := | Assignment | The assignment operator is a colon immediately followed by an equal sign. It is the only assignment operator in the language. You assign a right operand to a left operand, like a := b + c; This adds the numbers in variables b and c and then assigns the result to variable a. The addition occurs before the assignment due to operator precedence, which is covered later in this chapter. |