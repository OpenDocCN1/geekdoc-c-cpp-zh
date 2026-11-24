
Note how the use of the expression ROW_MAX * 2 in the definition of COLUMN_MAX maintains a 2:1 aspect ratio of the matrix dimensions, allowing the programmer to vary their size by changing just the value of ROW_MAX.

The following grammar rules for the two types of declarations show the placements of the static expressions in them:

```
numberDeclaration = identifierList ":" "constant" ":=" <static>expression ";"
range = "range" <static>simpleExpression ".." <static>simpleExpression
```

Syntactically, static expressions look just like other expressions. Their semantics are also similar, in that the applications of the arithmetic, comparison, and logical operators produce the expected results. However, to ensure that these results can be computed at compile time, static expressions cannot include variable or parameter references.

In TinyAda, the values of static expressions ultimately come from literals in the token stream, or from the values of constant names, including the two built-in symbolic constants, TRUE and FALSE. The two types of literals include integer and character values. The scanner translates the different source code representations of these to a single internal form—base 10 integers for all of the TinyAda integer representations and ASCII values for the 128 character literals. The internal forms of the two Boolean values are, by convention, the integers 0 for FALSE and 1 for TRUE. The parser uses these internal representations to evaluate all static expressions, as you will see shortly.

## 9.6.2 Entering the Values of Symbolic Constants

Each symbolic constant now has a value attribute in its symbol entry record. The method setValue installs this value, which must be an integer, for a list of constant identifiers. For example, when symbol entries for the built-in names TRUE and FALSE are initialized, their values must be entered as well:

```
private void initTable(){
...
entry = table.enterSymbol("TRUE");
entry.setRole(SymbolEntry.CONST);
entry.setType(BOOL_TYPE);
entry.setValue(1); // TRUE = 1, internally
entry = table.enterSymbol("FALSE");
entry.setRole(SymbolEntry.CONST);
entry.setType(BOOL_TYPE);
entry.setValue(0); // FALSE = 0, internally
}
```

The method numberOrObjectDeclaration must also install a value for the list of constant identifiers just processed. Working top-down, we assume that the method that parses the TinyAda expression on the right side of the := symbol also computes this value and returns it. However, there are three problems with simply reusing the current parsing method expression:

- 1. All expression methods already return a type descriptor, which is still needed for type checking and to set the type attributes of the constant identifiers and the subrange types.
- 2. These methods permit, through the current chain of calls to lower-level methods, the presence of variable and parameter names, as well as array indexed components.
- 3. Not all expressions are static, so some control mechanism must be provided to activate the computation of values when needed.

The first problem is easily solved by having each expression method return a symbol entry instead of a type descriptor. When the expression is static, the entry object can contain both the value and the type of the current expression. Each of these attributes is then available for use in further semantic processing.

The other two problems could be solved by passing a Boolean flag as a parameter to each expression method, to control the decisions about whether to compute a value and whether to accept only constant names. However, the additional logic and interface would complicate the implementation. Therefore, we adopt, at the cost of some redundant code, a strategy of defining a second set of methods that parse only static expressions.

Here is the code for numberOrObjectDeclaration, which shows a call of the new top-level method staticExpression:

```
/**
objectDeclaration = identifierList ":" typeDefinition ";"
numberDeclaration = identifierList ":" "constant" ":=" <staticExpression> ";"
*/
private void numberOrObjectDeclaration(){
    SymbolEntry list = identifierList();
    accept(Token.COLON, ":" expected");
    if (token.code == Token.CONST){
        list.setRole(SymbolEntry.CONST);
        token = scanner.nextToken();
        accept(Token.GETS, ":=" expected");
        SymbolEntry entry = staticExpression(); // Get the entry here and
        list.setType(entry.type); // then extract the type
        list.setValue(entry.value); // and the value.
    } else {
        list.setRole(SymbolEntry.VAR);
        list.setType(typeDefinition());
    }
    accept(Token.SEMI, "semicolon expected");
}
```

The method range receives the entries returned by the processing of two static simple expressions. The values in these entries must be installed as the lower and upper bounds of a new subrange type descriptor. The range method performs type checking on the simple expressions, as before, and now can check to see that the lower bound is less than or equal to the upper bound. The changes to the code for the method range are left as an exercise for the reader.

## 9.6.3 Looking Up the Values of Static Expressions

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
        acceptRole(SymbolEntry.CONST, "constant name expected");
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

Note that the method must create a new symbol entry object to contain the value and type information of a character literal or an integer literal. Otherwise, the entry is either that of the identifier or the one returned by the nested call to staticExpression.

## 9.6.4 Computing the Values of Static Expressions

The other static expression methods also pass a symbol entry object back to their callers. If no operators are encountered, this entry comes from the processing of a single subexpression. Otherwise, we must deal with two or more symbol entries, each of which is the result of parsing an operand expression. The types of these entries are checked, as before. The current operator is then applied to the values of each pair of entries to compute a new value. This value, suitably wrapped in a new symbol entry object, is then either returned or used in further computations.

As an example of this processing, we show the code for the method staticTerm, which computes and returns the value of one or more factors separated by multiplying operators. Here is the code, followed by an explanation:

```
/*
 * term = factor { multiplyingOperator factor }
 */
private SymbolEntry staticTerm(){
    SymbolEntry sl = staticFactor();
    if (multiplyingOperator.contains(token.code)){
        matchTypes(sl.type, INT_TYPE, "integer expression expected");
        while (multiplyingOperator.contains(token.code)){
            Token op = token;
            token = scanner.nextToken();
            SymbolEntry s2 = staticFactor();
            matchTypes(s2.type, INT_TYPE, "integer expression expected");
            sl = computeValue(sl.value, s2.value, op);
        }
    }
    return sl;
}
```

As before, this method checks the types of the operands only if it sees an operator. Now, however, those types are buried in symbol entries. Moreover, the method must remember the particular operator token just seen, using the temporary variable op, so that it can be used to compute the term's value. Finally, the helper method computeValue is passed the values of the two operands and the operator as parameters. This method computes the new value, installs it in a new symbol entry object, and returns this object to the term method for further processing. The definitions of the computeValue method and the remaining methods for parsing static expressions are left as exercises for the reader.
