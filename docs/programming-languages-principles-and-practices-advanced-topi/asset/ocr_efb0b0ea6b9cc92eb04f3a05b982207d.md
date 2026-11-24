The method range receives the entries returned by the processing of two static simple expressions. The values in these entries must be installed as the lower and upper bounds of a new subrange type descriptor. The range method performs type checking on the simple expressions, as before, and now can check to see that the lower bound is less than or equal to the upper bound. The changes to the code for the method range are left as an exercise for the reader.

# 9.6.3 Looking Up the Values of Static Expressions

The value of the simplest form of a static expression is encountered in the new method staticPrimary. This value will be an integer or character literal in the token stream or the value of a constant identifier. The structure of this method is similar to that of its nonstatic counterpart, with two exceptions. First, the new method returns a symbol entry. Second, the new method simply looks up an identifier rather than calling the method name. Here is the code for the method staticPrimary:

```
/*
primary = numericLiteral | name | "(" expression ")"
*/
SymbolEntry staticPrimary(){
    SymbolEntry entry = new SymbolEntry();
    switch (token.code){
    case Token.INT:
        entry.type = INT_TYPE;
        entry.value = token.integer;
        token = scanner.nextToken();
        break;
    case Token.CHAR:
        entry.type = CHAR_TYPE;
        entry.value = token.integer;
        token = scanner.nextToken();
        break;
    case Token.ID:
        entry = findId();
        acceptRole(Entry. SymbolEntry.CONST, "constant name expected");
        break;
    case Token.L_PAR:
        token = scanner.nextToken();
        entry = staticExpression();
        accept(Token.R_PAR, ")" expected");
        break;
    default: fatalError("error in primary");
    }
    return entry;
}
```