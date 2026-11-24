the scanner, it shifts the token into the stack. When it recognizes that the top few symbols on the stack constitute a right-hand side, it reduces those symbols to their left-hand side by popping them off the stack and pushing the left-hand side in their place. The role of the stack is the first important difference between top-down and bottom-up parsing: a top-down parser's stack contains a list of what the parser expects to see in the future; a bottom-up parser's stack contains a record of what the parser has already seen in the past.

# Canonical Derivations

We also noted earlier that the actions of a bottom-up parser trace out a right-most (canonical) derivation in reverse. The roots of the partial subtrees, left-to-right, together with the remaining input, constitute a sentential form of the right-most derivation. On the right-hand side of Figure 2.14, for example, we have the following series of steps:

# EXAMPLE 2.36 Derivation of an id list

| Stack contents (roots of partial trees) | Remaining input |
| :--- | :--- |
| ε | A, B, C; |
| id (A) | , B, C; |
| id (A) , | B, C; |
| id (A) , id (B) | , C; |
| id (A) , id (B) , | C; |
| id (A) , id (B) , id (C) | ; |
| id (A) , id (B) , id (C) | ; |
| id (A) , id (B) , id (C) id_list_tail | ; |
| id (A) , id (B) , id_list_tail | ; |
| id (A) id_list_tail | ; |
| id_list | ; |

The last four lines (the ones that don't just shift tokens into the forest) correspond to the right-most derivation:

```
id_list ==> id_list_tail
==> id , id_list_tail
==> id , id , id_list_tail
==> id , id , id ;
```

The symbols that need to be joined together at each step of the parse to represent the next step of the backward derivation are called the *handle* of the sentential form. In the parse trace above, the handles are underlined.

# EXAMPLE 2.37 Bottom-up grammar for the calculator language

In our id_list example, no handles were found until the entire input had been shifted onto the stack. In general this will not be the case. We can obtain a more realistic example by examining an LR version of our calculator language, shown in Figure 2.25. While the LL grammar of Figure 2.16 can be parsed bottom-up, the version in Figure 2.25 is preferable for two reasons. First, it uses a left-recursive production for stmt_list. Left recursion allows the parser to collapse long statement lists as it goes along, rather than waiting until the entire list is