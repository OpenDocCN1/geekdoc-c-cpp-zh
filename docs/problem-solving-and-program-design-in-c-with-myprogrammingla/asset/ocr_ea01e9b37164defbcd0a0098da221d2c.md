# NEW C CONSTRUCTS (continued)

| C Construct | Meaning |
| :--- | :--- |
| Implementation File<br>/* someib.c */<br>#include "somelib.h"<br>#include &lt;string.h&gt;<br>/* Purpose of function make_some */<br>some_t<br>make_some(int n,<br>    const char str[])<br>{<br>    some_t result;<br>    result.comp = n;<br>    strcpy(result.s, str);<br>    return (result);<br>}<br>/* other function definitions */ | someib.c is the implementation file associated with somelib.h. Its object file must be linked to any other program that includes somelib.h. |
| Macro Definition and Call<br>#define AVG(x,y) (((x) + (y)) / 2.0)<br>...<br>ans = AVG(2*a, b); | Preprocessor will replace each call to AVG by its macro expansion. Statement shown becomes ans = (((2*a) + (b)) / 2.0); |
| exit Function<br>/* Compute decimal equivalent of a<br>* common fraction<br>*/<br>double dec_equiv(int num, int denom)<br>{<br>    if (denom == 0) {<br>        printf("=Zero-divide: %d/%d\n", num, denom);<br>        exit(1);<br>    } else {<br>        return ((double)num /<br>            (double)denom);<br>    }<br>} | Function causes premature program termination if called with an invalid argument. |