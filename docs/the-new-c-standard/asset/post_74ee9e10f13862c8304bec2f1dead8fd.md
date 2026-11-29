
![](img/6ea6e31db55f4232776e312caa41a33e_233_0.png)

Figure 118.1: Number of physical lines spliced together to form one logical line (left; fitting a power law using MLE for the .c and .h files gives respectively an exponent of -2.1, x_min = 25, and -2.07, x_min = 43) and the number of logical lines, of a given length, after splicing (right). Based on the visible form of the .c and .h files.

## Example

```c
#include <stdio.h>

void f(void)
{
/*
In the following the two backslash characters do not cause two
line splices. There is a single line splice. This results in
a single double-quote character, causing undefined behavior.
*/
printf("\
n");

/* The above is not equivalent to printf("\n"); */

/*


* Below the backslash characters are on different lines.
*/
printf("\
n");
}
```

5) Implementations shall behave as if these separate phases occur, even though many are typically folded together in practice.

## Commentary

The phases of translation describe an intended effect, not an implementation strategy. It is not expected that implementations implement the different phases via different programs.

## Common implementations

Many translators do split up the job of translation between a number of programs. Typically one program performs preprocessing (translation phases 1–4), while another performs syntax, semantic analysis, and code generation (the last operation is not directly mentioned in the standard). The usual method of communicating between the two programs is via intermediate files. If the original source file has the name `f.c` and translator options are used to save the output of various translation phases, the file holding the preprocessed output is normally given the name `f.i` and the file holding any generated assembler code is given the name `f.s`. Phase 8 is nearly always performed by a separate program that can usually also handle languages other than C), a linker.

A compiler sold by Borland included a separate program to handle trigraphs (the programs handling other phases of translation did not include code to process trigraphs).

At least one program, lcc,[457] effectively only performs phase 7. It requires a third-party program to perform the earlier and later phases. The method of communication between phases is a file containing a sequence of characters that look remarkably like a preprocessed file (so lcc has to retokenize its input).

Source files, translation units and translated translation units need not necessarily be stored as files, nor need there be any one-to-one correspondence between these entities and any external representation.

## Commentary

The term *source file* has a common usage within computing and the term *source file* could be interpreted to imply that source code had to be stored in such files. While source files are commonly represented using a text file within a host file system there is no requirement to use such a representation.

A translator may chose to internally maintain information about the effect of including a system header (e.g., an internal symbol table of declared identifiers) that is accessed when the corresponding `#include` is encountered. In such an implementation there is no external representation of the system header.

This sentence was added by the response to DR #308.

## Other Languages

Languages which are defined by a written specification do not usually require that a particular external representation be used for source files. Languages defined by a particular implementation (e.g., PERL) require a source file representation that can be handled by that implementation.

## Common Implementations

Some implementations support what are known as *precompiled headers*.[765, 873] The contents of such headers have a form that has been partially processed through some phases of translation. The benefit of using precompiled headers is a, sometimes dramatic, improvement in rate of translation (figures of 20–70% have been reported).

Some software development environments (often called *IDEs*, Integrated Development Environments) hold the source code within some form of database. This database often includes version-control information, translator options, and other support information.

The description is conceptual only, and does not specify any particular implementation.

## Commentary

The term *as-if rule* (or sometimes *as-if principle*) occurs frequently in discussions involving the C Standard. This term is not defined in the C Standard, but is mentioned in the Rationale:

> An as-if principle is invoked repeatedly in this Rationale. The C89 Committee found that describing various aspects of the C language, library, and environment in terms of concrete models best serves discussion and presentation. Every attempt has been made to craft the models so that implementors are constrained only insofar as they must bring about the same result, as if they had implemented the presentation model; often enough the clearest model would make for the worst implementation.

A question sometimes asked regarding optimization is, "Is the rearrangement still conforming if the precomputed expression might raise a signal (such as division by zero)?" Fortunately for optimizers, the answer is "Yes," because any evaluation that raises a computational signal has fallen into an undefined behavior (§6.5), for which any action is allowable.

Essentially, a translator is free to do what it likes as long as the final program behaves, in terms of visible output and effects, as if the semantics of the abstract machine were being followed. In some instances the standard calls out cases based on the as-if rule.

This sentence was added by the response to DR #308.

## C++

> In particular, they need not copy or emulate the structure of the abstract machine. Rather, conforming implementations are required to emulate (only) the observable behavior of the abstract machine as explained below.5)

> This provision is sometimes called the “as-if” rule, because an implementation is free to disregard any requirement of this International Standard as long as the result is as if the requirement had been obeyed, as far as can be determined from the observable behavior of the program. For instance, an actual implementation need not evaluate part of an expression if it can deduce that its value is not used and that no side effects affecting the observable behavior of the program are produced.

A source file that is not empty shall end in a new-line character, which shall not be immediately preceded by backslash character before any such splicing takes place.

## Commentary

What should the behavior be if the last line of an included file did not end in a new-line? Should the characters at the start of the line following the **#include** directive be considered to be part of any preceding preprocessing token (from the last line of the included file)? Or perhaps source files should be treated as containing an implicit new-line at their end. This requirement simplifies the situation by rendering the behavior undefined.

Lines are important in preprocessor directives, although they are not important after translation phase 4. Treating two apparently separate lines, in two different source files, as a single line opens the door to a great deal of confusion for little utility.

## C90

The wording, “... before any such splicing takes place.”, is new in C99.

## Coding Guidelines

While undefined behavior will occur for this usage, instances of it occurring are so rare that it is not worth creating a coding guideline recommending against its use.

## Example

```
1 /*
2    * If this source file is #include'd by another source file, might
3    * some implementation splice its first line onto the last line?
4   */
5
6 void f(void)
7 {
8 }
```

## Commentary

Preprocessing tokens are created before any macro substitutions take place. The C preprocessor is thus a token preprocessor, not a character preprocessor. The base document was not clear on this subject and some implementors interpreted it as defining a character preprocessor. The difference can be seen in:

```c
1 #define a(b) printf("b=%d\n", b);
2 a(var);
```

The C preprocessor expands the above to:

```c
1 printf("var=%d\n", var);
```

while a character preprocessor would expand it to:

```c
1 printf("var=%d\n", var);
```

Linguists used the term *lexical analysis* to describe the process of collecting characters to form a word before computers were invented. This term is used to describe the process of building preprocessing tokens and in C's case would normally be thought to include translation phases 1–3. The part of the translator that performs this role is usually called a *lexer*. As well as the term *lexical*, the term *tokenizing* is also used.

## Common Implementations

Decomposing a source file into preprocessing tokens is straight-forward when starting from the first character. However, in order to provide a responsive interface to developers, integrated development environments often perform incremental lexical analysis[1466] (e.g., only performing lexical analysis on those characters in the source that have changed, or characters that are affected by the change).

## Coding Guidelines

The term *preprocessing token* is rarely used by developers. The term *token* is often used generically to apply to such entities in all phases of translation.

## Usage

The visible form of the .c files contain 30,901,028 (.h 8,338,968) preprocessing tokens (new-line not included); 531,677 (.h 248,877) /* * comments, and 52,531 (.h 27,393) // comments.

Usage information on white space is given elsewhere.

**125** A source file shall not end in a partial preprocessing token or in a partial comment.

## Commentary

What is a partial preprocessing token? Presumably it is a sequence of characters that do not form a preprocessing token unless additional characters are appended. However, it is always possible for the individual characters of a multiple-character processing token to be interpreted as some other preprocessing token (at worst the category "each non-white-space character that cannot be one of the above" applies).

For instance, the two characters "--" (where an additional period character is needed to create an ellipsis preprocessing token) represents two separate preprocessing tokens (e.g., two `--`s). The character sequence %:p represents the two preprocessing tokens # and % (rather than ##, had a ) followed).

The intent is to make it possible to be able perform low-level lexical processing on a per source file basis. That is, an #included file can be lexically analyzed separately from the file from which it was included. This means that developers only need to look at a single source file to know what preprocessing tokens it contains. It can also simplify the implementation.

The requirement that source files end in a new-line character means that the behavior is undefined if a line (physical or logical) starts in one source file and is continued into another source file.

In this phase a comment is an indivisible unit. A source file cannot contain part of such a unit, only a whole comment. That is, it is not possible to start a comment in one source file and end it in another source file.
