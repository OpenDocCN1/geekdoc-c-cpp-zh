
## B.1.8 Literals

literal:
- boolean-literal
- integer-literal
- real-literal
- character-literal
- string-literal
- null-literal

boolean-literal:
- true
- false

integer-literal:
- decimal-integer-literal
- hexadecimal-integer-literal

decimal-integer-literal:
- decimal-digits integer-type-suffix_opt

decimal-digits:
- decimal-digit
- decimal-digits decimal-digit

decimal-digit: one of
- 0
- 1
- 2
- 3
- 4
- 5
- 6
- 7
- 8
- 9

integer-type-suffix: one of
- U
- u
- L
- l
- UL
- Lu
- uL
- LU
- lU
- lu

hexadecimal-integer-literal:
- 0x hex-digits integer-type-suffix_opt
- 0X hex-digits integer-type-suffix_opt

hex-digits:
- hex-digit
- hex-digits hex-digit

hex-digit: one of
- 0
- 1
- 2
- 3
- 4
- 5
- 6
- 7
- 8
- 9
- A
- B
- C
- D
- E
- F
- a
- b
- c
- d
- e
- f

real-literal:
- decimal-digits . decimal-digits exponent-part_opt real-type-suffix_opt
- . decimal-digits exponent-part_opt real-type-suffix_opt
- decimal-digits exponent-part real-type-suffix_opt
- decimal-digits exponent-part real-type-suffix

exponent-part:
- e sign_opt decimal-digits
- E sign_opt decimal-digits

sign: one of
- +
- -

real-type-suffix: one of
- F
- f
- D
- d
- M
- m

character-literal:
- ' character '

character:
- single-character
- simple-escape-sequence
- hexadecimal-escape-sequence
- unicode-escape-sequence

single-character:
- Any character except ' (U+0027), \ (U+005C), and new-line-character

simple-escape-sequence: one of
- \'
- \\
- \"
- \?
- \a
- \b
- \f
- \n
- \r
- \t
- \v

hexadecimal-escape-sequence:
- \x hex-digit_opt hex-digit_opt hex-digit_opt hex-digit_opt

string-literal:
- regular-string-literal
- verbatim-string-literal

regular-string-literal:
- " regular-string-literal-characters_opt "

regular-string-literal-characters:
- regular-string-literal-character
- regular-string-literal-characters regular-string-literal-character

regular-string-literal-character:
- single-regular-string-literal-character
- simple-escape-sequence
- hexadecimal-escape-sequence
- unicode-escape-sequence

single-regular-string-literal-character:
- Any character except " (U+0022), \ (U+005C), and new-line-character

verbatim-string-literal:
- @ " verbatim-string-literal-characters_opt "

verbatim-string-literal-characters:
- verbatim-string-literal-character
- verbatim-string-literal-characters verbatim-string-literal-character

verbatim-string-literal-character:
- single-verbatim-string-literal-character
- quote-escape-sequence

single-verbatim-string-literal-character:
- Any character except "

quote-escape-sequence:
- ""

null-literal:
- null

## B.1.9 Operators and Punctuators

operator-or-punctuator: one of
- { }
- [ ]
- ( )
- .
- ,
- :
- ;
- +
- -
- *
- /
- %
- &
- |
- ^
- !
- ~
- =
- ==
- !=
- <=
- >=
- <<
- >>
- &&
- ||
- &=
- |=
- ^=
- +=
- -=
- *=
- /=
- %=

right-shift:
- >>

right-shift-assignment:
- >>=

## B.1.10 Preprocessing Directives

pp-directive:
- pp-declaration
- pp-conditional
- pp-line
- pp-diagnostic
- pp-region
- pp-pragma

conditional-symbol:
- Any identifier-or-keyword except true or false

pp-expression:
- whitespace_opt pp-or-expression whitespace_opt

pp-or-expression:
- pp-and-expression
- pp-or-expression whitespace_opt || whitespace_opt pp-and-expression

pp-and-expression:
- pp-equality-expression
- pp-and-expression whitespace_opt && whitespace_opt pp-equality-expression

pp-equality-expression:
- pp-unary-expression
- pp-equality-expression whitespace_opt == whitespace_opt pp-unary-expression
- pp-equality-expression whitespace_opt != whitespace_opt pp-unary-expression

pp-unary-expression:
- pp-primary-expression
- ! whitespace_opt pp-unary-expression

pp-primary-expression:
- true
- false
- conditional-symbol
- ( whitespace_opt pp-expression whitespace_opt )

pp-declaration:
- whitespace_opt # whitespace_opt define whitespace_opt conditional-symbol pp-new-line
- whitespace_opt # whitespace_opt undef whitespace_opt conditional-symbol pp-new-line

pp-new-line:
- whitespace_opt single-line-comment_opt new-line

pp-conditional:
- pp-if-section pp-elif-sections_opt pp-else-section_opt pp-endif

pp-if-section:
- whitespace_opt # whitespace_opt if whitespace pp-expression pp-new-line
- conditional-section_opt

pp-elif-sections:
- pp-elif-section
- pp-elif-sections pp-elif-section

pp-elif-section:
- whitespace_opt # whitespace_opt elif whitespace pp-expression pp-new-line
- conditional-section_opt

pp-else-section:
- whitespace_opt # whitespace_opt else pp-new-line conditional-section_opt

pp-endif:
- whitespace_opt # whitespace_opt endif pp-new-line

conditional-section:
- input-section
- skipped-section

skipped-section:
- skipped-section-part
- skipped-section skipped-section-part

skipped-section-part:
- skipped-characters_opt new-line
- pp-directive

skipped-characters:
- whitespace_opt not-number-sign input-characters_opt

not-number-sign:
- Any input-character except #

pp-diagnostic:
- whitespace_opt # whitespace_opt error pp-message
- whitespace_opt # whitespace_opt warning pp-message

pp-message:
- new-line
- whitespace input-characters_opt new-line

pp-region:
- pp-start-region conditional-section_opt pp-end-region

pp-start-region:
- whitespace_opt # whitespace_opt region pp-message

pp-end-region:
- whitespace_opt # whitespace_opt endregion pp-message

pp-line:
- whitespace_opt # whitespace_opt line whitespace line-indicator pp-new-line

line-indicator:
- decimal-digits whitespace_opt file-name
- decimal-digits
- default
- hidden

file-name:
- " file-name-characters "

file-name-characters:
- file-name-character
- file-name-characters file-name-character

file-name-character:
- Any input-character except "

pp-pragma:
- whitespace_opt # whitespace_opt pragma whitespace pragma-body pp-new-line

pragma-body:
- pragma-warning-body

pragma-warning-body:
- warning whitespace warning-action
- warning whitespace warning-action whitespace warning-list

warning-action:
- disable
- restore

warning-list:
- decimal-digits
- warning-list whitespace_opt , whitespace_opt decimal-digits

## B.2 Syntactic Grammar

### B.2.1 Basic Concepts

namespace-name:
- namespace-or-type-name

type-name:
- namespace-or-type-name

namespace-or-type-name:
- identifier type-argument-list_opt
- namespace-or-type-name . identifier type-argument-list_opt
- qualified-alias-member

### B.2.2 Types

type:
- value-type
- reference-type
- type-parameter

value-type:
- struct-type
- enum-type

struct-type:
- type-name:
  - simple-type
  - nullable-type

simple-type:
- numeric-type
- bool

numeric-type:
- integral-type
- floating-point-type
- decimal

integral-type:
- sbyte
- byte
- short
- ushort
- int
- uint
- long
- ulong
- char

floating-point-type:
- float
- double

nullable-type:
- non-nullable-value-type ?

non-nullable-value-type:
- type

enum-type:
- type-name

reference-type:
- class-type
- interface-type
- array-type
- delegate-type

class-type:
- type-name
- object
- dynamic
- string

interface-type:
- type-name

array-type:
- non-array-type rank-specifiers

non-array-type:
- type

rank-specifiers:
- rank-specifier
- rank-specifiers rank-specifier

rank-specifier:
- [ dim-separators_opt ]

dim-separators:
- ,
- dim-separators ,

delegate-type:
- type-name

type-argument-list:
- < type-arguments >

type-arguments:
- type-argument
- type-arguments , type-argument

type-argument:
- type

type-parameter:
- identifier

### B.2.3 Variables

variable-reference:
- expression

### B.2.4 Expressions

argument-list:
- argument
- argument-list , argument

argument:
- argument-name_opt argument-value

argument-name:
- identifier :

argument-value:
- expression
- ref variable-reference
- out variable-reference

primary-expression:
- primary-no-array-creation-expression
- array-creation-expression

primary-no-array-creation-expression:
- literal
- simple-name
- parenthesized-expression
- member-access
- invocation-expression
- element-access
- this-access
- base-access
- post-increment-expression
- post-decrement-expression
- object-creation-expression
- delegate-creation-expression
- anonymous-object-creation-expression
- typeof-expression
- checked-expression
- unchecked-expression
- default-value-expression
- anonymous-method-expression

simple-name:
- identifier type-argument-list_opt

parenthesized-expression:
- ( expression )
