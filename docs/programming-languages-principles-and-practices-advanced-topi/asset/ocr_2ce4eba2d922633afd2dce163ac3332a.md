```
/*
enumerationTypeDefinition = "(" identifierList ")"
*/
private void enumerationTypeDefinition(){
    accept(Token.L_PAR, "(" expected);
    SymbolEntry list = identifierList(); // Obtain the list of IDs
    list.setRole(SymbolRole.Ref.CONST); // All of the IDs are now constants
    accept(Token.R_PAR, ") expected");
}

/*
identifierList = identifier { "," identifier }
*/
private SymbolEntry identifierList(){
    SymbolEntry list = enterId();
    while (token.code == Token.COMMA){
        token = scanner.nextToken();
        list.append(enterId()); // Grow the list of entries
    }
    return list;
}
```

The remaining modifications to the parsing methods for role analysis is left as an exercise for the reader. Still other attributes of identifiers will be used to enforce further semantic restrictions in later chapters.

# Exercises

+   7.1 For the languages C and Java, give as precise binding times as you can for the following attributes. Explain your answers.
+   (a) The maximum number of significant digits in a real number
+   (b) The meaning of char
+   (c) The size of an array variable
+   (d) The size of an array parameter
+   (e) The location of a local variable
+   (f) The value of a constant
+   (g) The location of a function

+   7.2 Discuss the relative advantages of early binding and late binding.