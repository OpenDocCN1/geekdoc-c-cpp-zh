> > *If the source contains:*
> > `$??)`
> > *and the translator is operating in a locale where $ and the immediately following character represent a single multibyte character. Then the input stream consists of the multibyte characters: $ ? ? )*
> > *In another locale the input stream might consist of the multibyte characters: $ ? ? ) with the ?? being treated as a trigraph sequence and replaced by ].*

Table 116.1: Total number of characters and new-lines in the visible form of the .c and .h files.

| | .c files | .h files |
|---|---|---|
| total characters | 192,165,594 | 64,429,463 |
| total new-lines | 6,976,266 | 1,811,790 |
| non-comment characters | 144,568,262 | 43,485,916 |
| non-comment new-lines | 6,113,075 | 1,491,192 |

117 Trigraph sequences are replaced by corresponding single-character internal representations.

trigraph sequences phase 1

# Commentary

The replacement of trigraphs by their corresponding single-character occurs before preprocessing tokens are created. This means that the replacement happens for all character sequences, not just those outside of string literals and character constants.

213 trigraph sequences mappings

NX string literal

# Other Languages

Many languages are designed with an Ascii character set in mind, or do not contain a sufficient number of punctuators and operators that all characters not in a commonly available subset need to be used. Pascal specifies what it calls lexical alternatives for some lexical tokens.

667 integer character constant

# Common Implementations

Studies of translator performance have shown that a significant amount of time is consumed by lexing characters to form preprocessing tokens.[1469] In order to improve performance for the average case (trigraphs are not frequently used), one vendor (Borland) wrote a special program to handle trigraphs. A source file that contained trigraphs first had to be processed by this program; the resulting output file was then fed into the program that implemented the rest of the translator.

# Coding Guidelines

Because the replacement occurs in translation phase 1, trigraphs can have unexpected effects in string literals and character constants. Banning the use of trigraphs will not prevent a translator from replacing them if encountered in the source. Also, in string literal contexts the developers mind-set is probably not thinking of trigraphs, so such sequences are unlikely to be noticed anyway.

Sequences of ? characters may be needed within literals by the application. One solution is to replace the second of the ? characters by the escape sequence \?, unless a trigraph is what was intended.

Some guidelines suggest running translators in a nonstandard mode (some translators provide an option that causes trigraph sequences to be left unreplaced), if one exists, as a way of preventing trigraph replacement from occurring. Running a translator in a nonstandard mode is rarely a good idea; what of those developers who are aware of trigraphs and intentionally use them?

The use of trigraphs may overcome the problem of entering certain characters on keyboards. But visually they are not easily processed, or to be exact very few developers get sufficient practice reading trigraphs to be able to recognize them effortlessly. Digraphs were intended as a more readable alternative (the characters used are more effective memory prompts for recalling the actual character they represent; they are discussed elsewhere).

916 digraphs