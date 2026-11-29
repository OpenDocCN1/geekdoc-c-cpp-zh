# Coding Guidelines

Separating preprocessing tokens using white space is more than a curiosity or technical necessity (in a few cases). Experience has shown that white space can be used to make it easier for developers to recognize source code constructs. While optimal use of white space for this purpose may be the biggest single discourse topic among developers (commenting practices may be bigger), very little research has been carried out. Issues involving white space between preprocessing tokens are discussed in various subsections, including tokens, expressions, declarations, statements, and translation units.

# Example

Some preprocessing tokens require white space:

```
typedef int I; /* White-space character required. */

I j; /* White-space character required. */

int*p; /* No white-space character required. */

char
a[2]; /* new-line is a white-space character. */
```

# Usage

Table 770.3 shows the relative frequency of white space occurring before and after various kinds of tokens.

778 this consists of comments (described later), or white-space characters (space, horizontal tab, new-line, vertical tab, and form-feed), or both.

# Commentary

Comments are converted to a white-space character in translation phase 3. The new-line character (white space) causes source code to be displayed in lines. There are no universal character names representing white space.

# Other Languages

New-line is part of the syntax of some languages (e.g., Fortran prior to Fortran 95, Occam, and dialects of Basic). It serves to indicate the end of a statement. C (and C++) has a larger set of characters, which are explicitly defined as white space, than most other languages, which are often silent on the subject.

![](bbox=[0.25, 0.68, 0.75, 0.88])

Figure 777.1: Number of pp-token pairs having the given number of white-space characters them (does not include white space at the start of a line--i.e., indentation white space, and end-of-line is not counted as a white-space character). Based on the visible form of the .c and .h files.