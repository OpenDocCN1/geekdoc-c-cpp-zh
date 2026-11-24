```
expr → expr + expr | expr * expr | ( expr ) | number
number → number digit | digit
digit → 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9
```

Figure 6.4 A simple integer arithmetic expression grammar

Note the recursive nature of the rules: An expression can be the sum or product of two expressions, each of which can be further sums or products. Eventually, of course, this process must stop by selecting the number alternative, or we would never arrive at a string of terminals.

Note also that the recursion in the rule for number is used to generate a repeated sequence of digits. For example, the number 234 is constructed as in Figure 6.5.

```
number => number digit
=> number digit digit
=> digit digit digit
=> 2 digit digit
=> 23 digit
=> 234
```

Figure 6.5 A derivation for the number 234 using the grammar of Figure 6.4

This process could actually be performed by a scanner, as we have noted in the previous section, since it deals only with sequences of characters. Indeed, the grammar above has as its terminals only single character tokens such as + and 9, and the question of white space is ignored. We will return to this question in Section 6.7, but for simplicity we ignore scanning questions for the moment.

As a more complex example of a grammar in BNF, Figure 6.6 shows the beginning of a BNF description for the C language.

```
translation-unit → external-declaration
| translation-unit external-declaration
external-declaration → function-definition | declaration
function-definition → declaration-specifiers declarator
declaration-list compound-statement
| declaration-specifiers declarator compound-statement
| declaration-list compound-statement
| declarator compound-statement
declaration → declaration-specifiers ';'
| declaration-specifiers init-declarator-list ';'
init-declarator-list → init-declarator
```

Figure 6.6 Partial BNFs for C (adapted from Kernighan and Ritchie [1988]) (continues)