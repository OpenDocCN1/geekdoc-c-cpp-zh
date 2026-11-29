
![](img/6ea6e31db55f4232776e312caa41a33e_807_0.png)

Figure 806.1: Occurrence of unique identifiers whose significant characters match those of a different identifier (as a percentage of all unique identifiers in a program), for various numbers of significant characters. Based on the visible form of the .c files.

by readers, which in turn may be affected by their reasons for reading the source, plus cultural factors (e.g., direction in which they read text in their native language, or the significance of word endings in their native language). Characters occurring at both ends of an identifier are used by readers (at least native English- and French-speaking ones) when quickly scanning text.

**Cg 806.1** When performing similarity checks on identifiers, all characters shall be considered significant.

Any identifiers that differ in a significant character are different identifiers.

### Commentary

In many cases different identifiers also denote different entities. In some cases they denote the same entity (e.g., two different typedef names that are synonyms for the type int).

### Other Languages

This statement is common to all languages (but it does not always mean that they necessarily denote different entities).

### Coding Guidelines

Identifiers that differ in a single significant character may be considered to be

- different identifiers by a translator, but considered to be the same identifier by some readers of the source (because they fail to notice the difference).
- the same identifiers by a translator (because the difference occurs in a nonsignificant character), but considered to be different identifiers by some readers of the source (because they treat all characters as being significant).
- identifiers by both a translator and some readers of the source.

The possible reasons for readers making mistakes are discussed elsewhere, as are the guideline recommendations for reducing the probability that these developer mistakes become program faults.

### Example

```c
extern int e1;
extern long e1;
extern int a_longer_meaningful_name;
extern int a_longer_more_meaningful_name;
extern int a_meaningful_more_longer_name;
```

808 If two identifiers differ only in nonsignificant characters, the behavior is undefined.

### Commentary

When the obvious implementation strategy is to ignore the nonsignificant characters, the standard does not require implementations to use this strategy. To speed up identifier lookup many implementations use a hashed symbol table—the hash value for each identifier is computed from the sequence of characters it contains. Computing this hash value as the characters are read in, to form an identifier, saves a second pass over those same characters later. If nonsignificant characters were included in the original computed hash value, a subsequent occurrence of that identifier in the source, differing in nonsignificant characters, would result in a different hash value being calculated and a strong likelihood that the hash table lookup would fail.

Developers generally expect implementations to ignore nonsignificant characters. An implementation that behaved differently because identifiers differed in nonsignificant characters might not be regarded as being very user friendly. Highlighting misspellings that occur in nonsignificant characters is not always seen in a positive light by some developers.

### C++

In C++ all characters are significant, thus this statement does not apply in C++.

### Other Languages

Some languages specify that nonsignificant characters are ignored and have no effect on the program, while others are silent on the subject.

### Common Implementations

Most implementations simply ignore nonsignificant characters. They play no part in identifier lookup in symbol tables.

### Coding Guidelines

The coding guideline issues relating to the number of characters in an identifier that should be considered significant are discussed elsewhere.

809 Forward references: universal character names (6.4.3), macro replacement (6.10.3).

## 6.4.2.2 Predefined identifiers

### Semantics

810 The identifier __func__ shall be implicitly declared by the translator as if, immediately following the opening brace of each function definition, the declaration

```c
static const char __func__[] = "function-name";
```

appeared, where function-name is the name of the lexically-enclosing function.(61)

### Commentary

Implicitly declaring __func__ immediately after the opening brace in a function definition means that the first, developer-written declaration within that function can access it. Giving __func__ static storage duration enables its address to be referred to outside the lifetime of the function that contains it (e.g., enabling a call history to be displayed at some later stage of program execution). This is not a storage overhead because space needs to be allocated for the string literal denoted by __func__. The const qualifier ensures that any attempts to modify the value cause undefined behavior. The identifier __func__ has an array type, and is not a string literal, so the string concatenation that occurs in translation phase 6 is not applicable.

This identifier is useful for providing execution trace information during program testing. Developers who make use of UCNs may need to ensure that the library they use supports the character output required by them:

```c
#include <stdio.h>

void \u03C9CE(void)
{
    printf("Just entered %s\n", __func__);
}
```

The issue of wide characters in identifiers is discussed elsewhere.

Which function name is used when a function definition contains the inline function specifier? In:

```c
#include <stdio.h>

inline void f(void)
{
    printf("We are in %s\n", __func__);
}

int main(void)
{
    f();
    printf("We are in %s\n", __func__);
}
```

the name of the function f is output, even if that function is inlined into main.

### C90

Support for the identifier __func__ is new in C99.

### C++

Support for the identifier __func__ is new in C99 and is not available in the C++ Standard.

### Common Implementations

A translator only needs to declare __func__ if a reference to it occurs within a function. An obvious storage saving optimization is to delay any declaration until such time as it is known to be required. Another optimization is for the storage allocated for __func__ to exactly overlap that allocated to the string literal. Allocating storage for a string literal and copying the characters to the separately allocated object it initializes is not necessary when that object is defined using the const qualifier. gcc also supports the built-in form __FUNCTION__.

### Example

Debugging code in functions can provide useful information. But when there are lots of functions, the quantity of useless information can be overwhelming. Controlling which functions are to output debugging information by using conditional compilation requires that code be edited and the program rebuilt.

The names of functions can be used to dynamically control which functions are to output debugging information. This control not only reduces the amount of information output, but can also reduce execution time by orders of magnitude (output can be a resource-intense operation).

```c
typedef struct f_rec {
    char *func_name;
    Bool enabled;
    struct f_rec *next;
} func_list;

extern _Bool func_lookup(func_list * , char *);

/*
 * Use the name of the function to control whether debugging is
 * switched on/off.  lookup is only called the first time this code
 * is executed, thereafter the value f_1->enabled can be used.
 */
#define D_func_trace(func_name, code) \
    if (static func_list * f_1 = NULL; \
        (f_1 ? f_1->enabled : lookup(&f_1, func_name)) \
    ) (code)

#include <stdio.h>

#include "flookup.h"

/*
 * A fixed list of functions and their debug mode.
 * We could be more clever and make this a list which
 * could be added to as a program executes.
 */
/* */
static struct {
    char *func_name;
    _Bool enabled;
    func_list *traces_seen;
} lookup_table[] = {
    { "abc", true, NULL,
      NULL, false, NULL
    };
};
_Bool func_lookup(func_list *f_list, char *f_name)
{
    /*
     * Loop through lookup_table looking for a match against f_name.
     * If a match is found, add f_list to the traces_seen list and
     * return the value of enabled for that entry.
     */
    ...
}
void change_enabled_setting(char *f_name, _Bool new_enabled)
{
    /*
     * Loop through lookup_table looking for a match against f_name.
     * If a match is found, loop over its traces_seen list setting
     * the enabled flag to new_enabled.
     */
    ...
    /* This function can switch on/off the debugging output from
     * any registered function.
     */
}
```

811 This name is encoded as if the implicit declaration had been written in the source character set and then translated into the execution character set as indicated in translation phase 5.

### Commentary

Having the name appearing as if in translation phase 5 avoids any potential issues caused by macro names
