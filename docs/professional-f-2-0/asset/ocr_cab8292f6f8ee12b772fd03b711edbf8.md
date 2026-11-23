In addition, F# reserves a special syntax when an identifier ends in ?, !, or # for its own use. The most obvious example of this is the let! syntax used for asynchronous workflows. Again, even should the language permit their use in later versions of the language, avoid using them.

Some sample identifiers, and illegal identifiers, appear here:

```
let y = 1
let aReallyLongIdentifierName = 2
let _underscoresAre_OK_too = 3
let _someNumbers1234AfterALetter = 4
```

Note that, as with all Microsoft Visual Studio-integrated languages, the IDE flags illegal identifiers with the ubiquitous “red-squiggly.”

> Like most languages, F# has its share of surprise moments, in which something that works generates unexpected results. One interesting edge case emerges within the language; if an identifier containing the & symbol is used, it appears to work. For example, consider let abc&foo = 5. However, what’s happening here is not the creation of a single identifier, but two identifiers (one on each side of the &), each with the same value.

For those situations in which F# has to consume an identifier (a class, method, field, property, or some other element) from an assembly that happens to have the same syntax as a reserved word, F# enables for a double-backtick syntax that permits the “escaping” of the identifier: Simply wrap the otherwise prohibited term in double-backtick characters (as in `assert`), and the F# parser will gladly accept it. As a general rule, however, F# developers should avoid using this syntax for the purpose of overloading existing F# keywords or reserved words, and should take care to avoid creating identifiers that will conflict with other languages’ reserved words that are likely to consume F# assemblies (such as C# and Visual Basic), assuming it can be helped at all. This syntax is mostly intended for making it easier to consume assemblies written in non-F# languages, where other programmers accidentally created identifiers that conflict with F# reserved words.

# PREPROCESSOR DIRECTIVES

F#, like C#, uses “hash tags” to indicate preprocessor directives, directions to the parser on how to consider the act of parsing. F# employs a small number of preprocessor directives, all of which use the traditional C-style hash syntax, such as #line or #light. These are processed by the compiler before considering any other aspect of the language, and aside from whatever effect they have during compilation, provide no runtime overhead or impact. The full list of preprocessor directives recognized by the F# compiler is given here:

+   > #line: Sets the line number for the source file immediately following this line. By default, the first line in an F# file is 1.

+   > #if #else #endif: As the names imply, these directives evaluate whether an identifier has been defined (typically using the -define flag given to the compiler) at compile-time, and