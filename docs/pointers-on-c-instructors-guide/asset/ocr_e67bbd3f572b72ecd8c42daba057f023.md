```
```c
/*
 ** Process a pattern string by copying digits from a digit string into it, ala
 ** the IBM 360 "edit" instruction.
 */
#define NULLL
0
#define NUL '\0'
#define DIGIT_SELECTOR ' #'
#define SIGNIFICANCE_START '!'
#define TRUE 1
#define FALSE 0
#define reg register

char *
edit( reg char *pattern, reg char *digits )
{
 reg int digit;
 reg int pat_char;
 reg int fill;
 reg int significance;
 reg char *first_digit;

/*
 ** Check for missing data, and get fill character.
 */
if( pattern == NULLL || digits == NULLL || ( fill = *pattern ) == '\0' )
return NULLL;

first_digit = NULLL;
significance = FALSE;

/*
 ** Process pattern string one by one.
 */
while( ( pat_char = *++pattern ) != NUL ){
/*
 ** See what meaning the pattern character has.
 */
switch( pat_char ){
case DIGIT_SELECTOR:
case SIGNIFICANCE_START:
if( ( digit = *digits++ ) == NUL ){
*pattern = NUL;
return first_digit;
}
}

if( digit == ' ' )
digit = '0';
```
```