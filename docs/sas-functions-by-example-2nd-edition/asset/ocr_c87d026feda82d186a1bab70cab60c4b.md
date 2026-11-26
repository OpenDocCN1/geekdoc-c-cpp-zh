# Function That Releases Memory Used by a Regular Expression

# Function: CALL PRXFREE

Purpose: To free resources that were allocated to a Perl regular expression (usually used with a test for end-of-file). If you do not call PRXFREE, the resources used will be freed when the DATA step ends.

Syntax: CALL PRXFREE (pattern-id)

pattern-id is the value returned from the PRXPARSE function.

# Examples

For this example, the statement PATTERN = PRXPARSE (" /\d/ ") preceded the call to PRXFREE.

| Function | Returns |
| :--- | :--- |
| PRXFREE (PATTERN) | Sets the value returned by PRXPARSE to missing |

# Program 2.13: Data cleaning example using PRXPARSE and CALL PRXFREE

```
***Primary functions: PRXPARSE, PRXMATCH, CALL PRXFREE;

data invalid;
   ***Valid ID's are 1 to 3 digits with possible leading blanks;
   infile 'c:\books\functions\slnums.dat' end=last;
   if _n_ = 1 then Valid = prxparse("/\d\d\d/|\d\d/|\d/");
   /*

   /\d\d\d/   matches three digits
   (single blank)\d\d  matches a blank followed by two digits
   (two blanks)\d   matches two blanks followed by one digit

   */
```