
> > *If the source contains:*
> > `$??)`
> > *and the translator is operating in a locale where $ and the immediately following character represent a single multibyte character. Then the input stream consists of the multibyte characters: $ ? ? )*
> > *In another locale the input stream might consist of the multibyte characters: $ ? ? ) with the ?? being treated as a trigraph sequence and replaced by }.*

Table 116.1: Total number of characters and new-lines in the visible form of the .c and .h files.

| | .c files | .h files |
|---|---|---|
| total characters | 192,165,594 | 64,429,463 |
| total new-lines | 6,976,266 | 1,811,790 |
| non-comment characters | 144,568,262 | 43,485,916 |
| non-comment new-lines | 6,113,075 | 1,491,192 |

117 Trigraph sequences are replaced by corresponding single-character internal representations.

### trigraph sequences phase 1

## Commentary

The replacement of trigraphs by their corresponding single-character occurs before preprocessing tokens are created. This means that the replacement happens for all character sequences, not just those outside of string literals and character constants.

### 213 trigraph sequences mappings

## Other Languages

Many languages are designed with an ASCII character set in mind, or do not contain a sufficient number of punctuators and operators that all characters not in a commonly available subset need to be used. Pascal specifies what it calls lexical alternatives for some lexical tokens.

### 667 integer character constant

## Common Implementations

Studies of translator performance have shown that a significant amount of time is consumed by lexing characters to form preprocessing tokens.[1469] In order to improve performance for the average case (trigraphs are not frequently used), one vendor (Borland) wrote a special program to handle trigraphs. A source file that contained trigraphs first had to be processed by this program; the resulting output file was then fed into the program that implemented the rest of the translator.

## Coding Guidelines

Because the replacement occurs in translation phase 1, trigraphs can have unexpected effects in string literals and character constants. Banning the use of trigraphs will not prevent a translator from replacing them if encountered in the source. Also, in string literal contexts the developers' mind-set is probably not thinking of trigraphs, so such sequences are unlikely to be noticed anyway.

Sequences of ? characters may be needed within literals by the application. One solution is to replace the second of the ? characters by the escape sequence \?, unless a trigraph is what was intended.

Some guidelines suggest running translators in a nonstandard mode (some translators provide an option that causes trigraph sequences to be left unreplaced), if one exists, as a way of preventing trigraph replacement from occurring. Running a translator in a nonstandard mode is rarely a good idea; what of those developers who are aware of trigraphs and intentionally use them?

The use of trigraphs may overcome the problem of entering certain characters on keyboards. But visually they are not easily processed, or to be exact very few developers get sufficient practice reading trigraphs to be able to recognize them effortlessly. Digraphs were intended as a more readable alternative (the characters used are more effective memory prompts for recalling the actual character they represent; they are discussed elsewhere).

### 916 digraphs

## Example

```
 1  #include <stdio.h>
 2
 3  void f(void)
 4  {
 5    printf("??s");  /* Prints # # */
 6    printf("??n");  /* Prints ??n */
 7    printf("??s");  /* Prints ??s */
 8  }
```

## Usage

The visible form of the `.c` files contain 8 trigraphs (.h 0).

- 2. Each instance of a backslash character (`\`) immediately followed by a *new-line* character is deleted, splicing physical source lines to form logical source lines.

### Commentary

This process is commonly known as *line splicing*. The preprocessor grammar requires that a directive exists on a single logical source line. The purpose of this rule is to allow multiple physical source lines to be spliced to form a single logical source line so that preprocessor directives can span more than one line. Prior to the introduction of string concatenation, in C90, this functionality was also used to create string literals that may have been longer than the physical line length, or could not be displayed easily by an editor.

Emailing source code is now common. Some email programs limit the number of characters on a line and will insert line breaks if this limit is exceeded. Human-written source might not form very long lines, but automatically generated source can sometimes contain very long identifier names.

#### C++

The first sentence of 2.1p2 is the same as C90.

The following sentence is not in the C Standard:

> > *If, as a result, a character sequence that matches the syntax of a universal-character-name is produced, the behavior is undefined.*

```
 1  #include <stdio.h>
 2
 3  int \uIF,  /* Undefined behavior */
 4  SF;        /* defined behavior */
 5
 6  void f(void)
 7  {
 8    printf("\u0123"); /* No UCNs. */
 9    printf("\u0123");  /* same as above, no UCNs */
10    0123; /* undefined, character sequence that matches a UCN */
11  }
```

## Common Implementations

Some implementations use a fixed-length buffer to store logical source lines. This does not necessarily imply that there is a fixed limit on the maximum number of characters on a line. But encountering a line longer than the input buffer can complicate the generation of log files and displaying the input line with any associated diagnostics. Both quality-of-implementation issues are outside the scope of the standard.

### Coding Guidelines

A white-space character is sometimes accidentally placed after a backslash. This can occur when source files are ported, unconverted between environments that use different end-of-line conventions; for instance, reading MS-DOS files under Linux. The effect is to prevent line splicing from occurring and invariably causes a translator diagnostic to be issued (often syntax-related). This is an instance of unintended behavior and no guideline recommendation is made.

### 292 limit characters on line

The limit on the number of characters on a logical source line is very unlikely to be reached in practice and line splicing is rarely used outside of preprocessing directives. Existing source sometimes uses line splicing to create a string literal spanning more than one source code line. The reason for this usage often is originally based on having to use a translator that did not support string literal concatenation.

### Example

```c
1  #include <stdio.h>
2
3  #define X ??/
4      (1+1) /% ??/ -> \ */

5  extern int g\
6  1\
7  o\
8  b
9 ;
10
11 void f(void)
12 {
13   if (glob)
14   {
15     printf("Something so verbose we need\
16 to split it over more than one line\n");
17     printf ("Something equally verbose but at"
18            " least we have some semblance of visual layout\n");
19   }
20
21   printf("\u0123");  /* No UCNs. */
22   printf("\
23 \u0123");         /* Same as above, no UCNs. */
24
25   printf("\
26 \n");             /* No new-line output. */
27 }
```

### Usage

In the visible form of the .c files 0.21% (.h 4.7%) of all physical lines are spliced. Of these line splices 33% (.h 7.8%) did not occur within preprocessing directives (mostly in string literals).

119 Only the last backslash on any physical source line shall be eligible for being part of such a splice.

### Commentary

A series of backslash characters at the end of a line does not get consumed (assuming there are sufficient empty following lines). This is a requirement that causes no code to be written in the translator, as opposed to a requirement that needs code to be written to implement it.

### C90

This fact was not explicitly specified in the C90 Standard.

### C++

The C++ Standard uses the wording from C90.
