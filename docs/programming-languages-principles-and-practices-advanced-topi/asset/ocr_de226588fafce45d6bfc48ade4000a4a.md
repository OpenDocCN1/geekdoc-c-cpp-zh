+   3. The Scanner class recognizes and generates tokens in a stream of characters and returns these tokens to the parser. The Scanner class also detects any lexical errors.

+   4. The Parser class uses a recursive descent strategy to recognize phrases in a stream of tokens. Unlike the scanner, which continues to generate tokens after lexical errors, the parser halts execution upon encountering the first syntax error in a source program.

The flow of data among these classes is shown in Figure 6.29.

![](bbox=[0.223, 0.302, 0.772, 0.43])

Figure 6.29 Data flow in the TinyAda syntax analyzer

Complete source code for the Token, Charrio, and Scanner classes and a partially completed Parser class can be found on the book's Web site. Also available are two user interfaces for the program, one that is terminal-based and one that is GUI-based. If you want to execute a completed version of the parser, executable jar files for both versions are available as well. In this section, we focus on the development of several parsing methods, and leave the rest as exercises for the reader.

The Parser object receives tokens from the Scanner object and sends error messages to the Charrio object. At program startup, the parser's constructor receives these two objects as parameters and saves references to them in instance variables. The parser also includes instance variables for the current token in the input stream and for several sets of tokens. These sets include some of TinyAda's operator symbols and the tokens that begin various declarations and statements in the language (described earlier in this chapter as First Sets). Figure 6.30 shows the Java code for the parser's instance variable declarations and their initialization.

```
public class Parser extends Object{
private Charrio charrio;
private Scanner scanner;
private Token token;
private Set<Integer> addingOperator,
multiplyingOperator,
relationalOperator,
basicDeclarationHandles,
statementHandles;
```

Figure 6.30 The constructor and data for the Parser class (continues)