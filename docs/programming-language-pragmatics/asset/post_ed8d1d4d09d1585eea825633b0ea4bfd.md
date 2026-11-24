
ing an identifier to the parser, the scanner looks it up in a hash table or trie (a tree of branching paths) to make sure it isn't really a keyword.10

Whenever one legitimate token is a prefix of another, the "longest possible token" rule says that we should continue scanning. If some of the intermediate strings are not valid tokens, however, we can't tell whether a longer token is possible without looking more than one character ahead. This problem arises with dot characters (periods) in C. Suppose the scanner has just seen a 3 and has a dot coming up in the input. It needs to peek at characters beyond the dot in order to distinguish between 3.14 (a single token designating a real number), 3 . foo (three tokens that the scanner should accept, even though the parser will object to seeing them in that order), and 3 ... foo (again not syntactically valid, but three separate tokens nonetheless). In general, upcoming characters that a scanner must examine in order to make a decision are known as its look-ahead. In Section 2.3 we will see a similar notion of look-ahead tokens in parsing.

### EXAMPLE 2.17 The nontrivial prefix problem

### EXAMPLE 2.18 Look-ahead in Fortran scanning

In messier languages, a scanner may need to look an arbitrary distance ahead. In Fortran IV, for example, D0 5 I = 1, 25 is the header of a loop (it executes the statements up to the one labeled 5 for values of I from 1 to 25), while D0 5 I = 1.25 is an assignment statement that places the value 1.25 into the variable D05I. Spaces are ignored (in pre-Fortran 90) Fortran input, even in the middle of variable names. Moreover, variables need not be declared, and the terminator for a DO loop is simply a label, which the parser can ignore. After seeing D0, the scanner cannot tell whether the 5 is part of the current token until it reaches the comma or dot. It has been widely (but apparently incorrectly) claimed that NASA's Mariner 1 space probe was lost due to accidental replacement of a comma with a dot in a case similar to this one in flight control software.11 Dialects of Fortran starting with Fortran 77 allow (in fact encourage) the use of alternative syntax for loop headers, in which an extra comma makes misinterpretation less likely: DO 5 I = 1, 25. ■

## DESIGN & IMPLEMENTATION

## 2.5 Longest possible tokens

A little care in syntax design—avoiding tokens that are nontrivial prefixes of other tokens—can dramatically simplify scanning. In straightforward cases of prefix ambiguity, the scanner can enforce the "longest possible token" rule automatically. In Fortran, however, the rules are sufficiently complex that no purely lexical solution suffices. Some of the problems, and a possible solution, are discussed in an article by Dyadkin [Dya95].

10 Many languages include predefined identifiers (e.g., for standard library functions), but these are not keywords. The programmer can redefine them, so the scanner must treat them the same as other identifiers. Contextual keywords, similarly, must be treated by the scanner as identifiers.

11 In actuality, the faulty software for Mariner 1 appears to have stemmed from a missing "bar" punctuation mark (indicating an average) in handwritten notes from which the software was derived [Cer89, pp. 202–203]. The Fortran D0 loop error does appear to have occurred in at least one piece of NASA software, but no serious harm resulted [Web89].

### 2.2.3 Table-Driven Scanning

### EXAMPLE 2.19 Table-driven scanning

In the preceding subsection we sketched how control flow—a loop and nested case statements—can be used to represent a finite automaton. An alternative approach represents the automaton as a data structure: a two-dimensional *transition table*. A driver program (Figure 2.11) uses the current state and input character to index into the table. Each entry in the table specifies whether to move to a new state (and if so, which one), return a token, or announce an error. A second table indicates, for each state, whether we might be at the end of a token (and if so, which one). Separating this second table from the first allows us to notice when we pass a state that might have been the end of a token, so we can back up if we hit an error state. Example tables for our calculator tokens appear in Figure 2.12.

Like a handwritten scanner, the table-driven code of Figure 2.11 looks tokens up in a table of keywords immediately before returning. An outer loop serves to filter out comments and "white space"—spaces, tabs, and newlines. ■

### 2.2.4 Lexical Errors

The code in Figure 2.11 explicitly recognizes the possibility of *lexical errors*. In some cases the next character of input may be neither an acceptable continuation of the current token nor the start of another token. In such cases the scanner must print an error message and perform some sort of recovery so that compilation can continue, if only to look for additional errors. Fortunately, lexical errors are relatively rare—most character sequences do correspond to token sequences—and relatively easy to handle. The most common approach is simply to:

- throw away the current, invalid token
- skip forward until a character is found that can legitimately begin a new token
- restart the scanning algorithm
- count on the error-recovery mechanism of the parser to cope with any cases in which the resulting sequence of tokens is not syntactically valid

Of course the need for error recovery is not unique to table-driven scanners; any scanner must cope with errors. We did not show the code in Figure 2.5, but it would have to be there in practice.

```
state = 0 . number_of_states
token = 0 . number_of_tokens
scan_tab : array [char , state] of record
    action : (move , recognize , error)
    new_state : state
token_tab : array [state] of token -- what to recognize
keyword_tab : set of record
    k_image : string
    k_token : token
-- these three tables are created by a scanner generator tool

tok : token
cur_char : char
remembered_chars : list of char
repeat
    cur_state : state := start_state
    image : string := null
    remembered_state : state := 0 -- none
    loop
        read_cur_char
        case scan_tab[cur_char , cur_state].action
        move:
            if token_tab[cur_state] <> 0
            -- this could be a final state
                remembered_state := cur_state
                remembered_chars := ε
            add cur_char to remembered_chars
            cur_state := scan_tab[cur_char , cur_state].new_state
        recognize:
            tok := token_tab[cur_state]
            unread cur_char -- push back into input stream
            exit inner loop
        error:
            if remembered_state <> 0
                tok := token_tab[remembered_state]
                unread remembered_chars
                remove remembered_chars from image
                exit inner loop
            -- else print error message and recover; probably start over
            append cur_char to image
        -- end inner loop
    until tok <> {white_space , comment}
    look image up in keyword_tab and replace tok with appropriate keyword if found
    return (tok , image)
```

### figure 2.11 Driver for a table-driven scanner, with code to handle the ambiguous case in which one valid token is a prefix of another; but some intermediate string is not.

| State | space, tab | newline | / | * | ( | ) | + | - | : | = | . | digit | letter | other |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 17 | 17 | 2 | 10 | 6 | 7 | 8 | 9 | 11 | - | 13 | 14 | 16 | - |
| 2 | - | - | 3 | 4 | - | - | - | - | - | - | - | - | - | div |
| 3 | 3 | 18 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| 4 | 4 | 4 | 4 | 5 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 |
| 5 | 4 | 4 | 18 | 5 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 |
| 6 | - | - | - | - | - | - | - | - | - | - | - | - | - | lparen |
| 7 | - | - | - | - | - | - | - | - | - | - | - | - | - | rparen |
| 8 | - | - | - | - | - | - | - | - | - | - | - | - | - | plus |
| 9 | - | - | - | - | - | - | - | - | - | - | - | - | - | minus |
| 10 | - | - | - | - | - | - | - | - | - | - | - | - | - | times |
| 11 | - | - | - | - | - | - | - | - | - | 12 | - | - | - | - |
| 12 | - | - | - | - | - | - | - | - | - | - | - | - | - | assign |
| 13 | - | - | - | - | - | - | - | - | - | - | - | 15 | - | - |
| 14 | - | - | - | - | - | - | - | - | - | 15 | 14 | - | - | number |
| 15 | - | - | - | - | - | - | - | - | - | - | - | 15 | - | number |
| 16 | - | - | - | - | - | - | - | - | - | - | - | 16 | 16 | identifier |
| 17 | 17 | 17 | - | - | - | - | - | - | - | - | - | - | - | white space |
| 18 | - | - | - | - | - | - | - | - | - | - | - | - | - | comment |

Figure 2.12 Scanner tables for the calculator language. These could be used by the code of Figure 2.11. States are numbered as in Figure 2.6, except for the addition of two states--17 and 18--to "recognize" white space and comments. The right-hand column represents table token.tab; the rest of the figure is scan.tab. Numbers in the table indicate an entry for which the corresponding action is move. Dashes appear where there is no way to extend the current token. If the corresponding entry in token.tab is nonempty, then action is recognize; otherwise, action is error. Table keyword.tab (not shown) contains the strings read and write.

The code in Figure 2.11 also shows that the scanner must return both the kind of token found and its character-string image (spelling); again this requirement applies to all types of scanners. For some tokens the character-string image is redundant: all semicolons look the same, after all, as do all while keywords. For other tokens, however (e.g., identifiers, character strings, and numeric constants), the image is needed for semantic analysis. It is also useful for error messages: "undeclared identifier" is not as nice as "foo has not been declared."

### 2.2.5 Pragmas

Some languages and language implementations allow a program to contain constructs called pragmas that provide directives or hints to the compiler. Pragmas that do not change program semantics—only the compilation process—are sometimes called significant comments. In some languages the name is also appropriate because, like comments, pragmas can appear anywhere in the source program. In this case they are usually processed by the scanner: allowing them anywhere in the grammar would greatly complicate the parser. In most languages,
