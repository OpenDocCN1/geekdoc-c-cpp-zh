# Other Languages

Until recently many computer languages did not attempt to be as worldly as C, requiring what might be called an Ascii keyboard. Pascal specifies what it calls lexical alternatives for some lexical tokens. The character sequences making up these lexical alternatives are only recognized in a context where they can form a single, complete token.

# Common Implementations

On the Apple Macintosh host, the notation '?????' is used to denote the unknown file type. Translators in this environment often disable trigraphs by default to prevent unintended replacements from occurring.

trigraph sequences mappings

```
```
??= #   ??/ \   ??' ^   ??( [   ??) ]
??! |   ??< {   ??> }   ??- ~
```
```

# Commentary

The above sequences were chosen to minimize the likelihood of breaking any existing, conforming, C source code.

# Other Languages

Many languages use a small subset, or none, of these problematic source characters, reducing the potential severity of the problem. The Pascal standard specifies (. and .) as alternative lexical representations of [ and ] respectively.

# Common Implementations

Recognizing trigraph sequences entails a check against every character read in by the translator. Performance profiling of translators has shown that a large percentage of time is spent in the lexer. A study by Waite [1469] found 41% of total translation time was spent in a handcrafted lexer (with little code optimization performed by the translator). An automatically produced lexer, the lex tool was used, consumed 3 to 5 as much time.

One vendor, Borland, who used to take pride, and was known, for the speed at which their translators operated, did not include trigraph processing in the main translator program. A stand-alone utility was provided to perform trigraph processing. Those few programs that used trigraphs needed to be processed by this utility, generating a temporary file that was processed by the main translator program. While using this pre-processor was a large overhead for programs that used trigraphs, performance was not degraded for source code that did not contain them.

# Usage

There are insufficient trigraphs in the visible form of the .c files to enable any meaningful analysis of the usage of different trigraphs to be made.

trigraph sequences no other

# No other trigraph sequences exist.

# Commentary

The set of characters for which trigraphs were created to provide an alternative spelling are known, and unlikely to be extended.

# Coding Guidelines

Although no other trigraph sequences exist, sequences of two adjacent question marks in string literals may lead to confusion. Developers may be unsure about whether they represent a trigraph or not. Using the escape sequence \? on at least one of these questions marks can help clarify the intent.

# Example

```
```c
1   char *unknown_trigraph = "??+*";
2   char *cannot_be_trigraph = "??/--";
```
```