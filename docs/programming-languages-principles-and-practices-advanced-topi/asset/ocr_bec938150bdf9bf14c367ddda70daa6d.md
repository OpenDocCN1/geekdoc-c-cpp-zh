```
public Parser(CharIO c, Scanner s){
    chario = c;
    scanner = s;
    inithandles();
    token = scanner.nextToken();
}

private void inithandles(){
    addingOperator = new HashSet<Integer>();
    addingOperator.add(Token.PLUS);
    addingOperator.add(Token.MINUS);
    multiplyingOperator = new HashSet<Integer>();
    multiplyingOperator.add(Token.MUL);
    multiplyingOperator.add(Token.DIV);
    multiplyingOperator.add(Token.MOD);
    relationalOperator = new HashSet<Integer>();
    relationalOperator.add(Token.EQ);
    relationalOperator.add(Token.NE);
    relationalOperator.add(Token.LE);
    relationalOperator.add(Token.GE);
    relationalOperator.add(Token.LT);
    relationalOperator.add(Token.GT);
    basicDeclarationhandles = new HashSet<Integer>();
    basicDeclarationhandles.add(Token.TYPE);
    basicDeclarationhandles.add(Token.ID);
    basicDeclarationhandles.add(Token.PROC);
    statementHandles = new HashSet<Integer>();
    statementHandles.add(Token.EXIT);
    statementHandles.add(Token.ID);
    statementHandles.add(Token.IF);
    statementHandles.add(Token.LOOP);
    statementHandles.add(Token.NULL);
    statementHandles.add(Token.WHILE);
}
// Other parsing methods go here
}
```

# Figure 6.30 The constructor and data for the Parser class

After the main application program instantiates the parser, it runs the method parse on this object to commence the syntax analysis. This method will either return normally if the source program has no syntax errors, or throw an exception when the first syntax error is encountered. The utility methods accept and fatalError collaborate to check for an expected token and throw an exception if an error occurs. Here is the code for these three Parser methods: