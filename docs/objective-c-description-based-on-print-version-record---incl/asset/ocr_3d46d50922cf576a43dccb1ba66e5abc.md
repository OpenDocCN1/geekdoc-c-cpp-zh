# To use the Objective-C conditional operator:

+   1. Create a new program named conditional.m.
+   2. In conditional.m, enter the code shown in Listing 2.11.
+      This code creates the temperature variable and the statement that uses the conditional operator to make sure the temperature is capped.
+   3. Add the code to display the results (Listing 2.12).
+   4. Save conditional.m.
+   5. Run the conditional.m program.
+      You should see the following:
+      The temperature is 72.

```
#include <stdio.h>
int main(void)
{
    int temperature = 78;
    temperature = temperature > 72 ?
    temperature = 72 : temperature;
    .
    .
    .
}
Listing 2.11 Starting conditional.m.
```

```
#include <stdio.h>
int main(void)
{
    int temperature = 78;
    temperature = temperature > 72 ?
    temperature = 72 : temperature;
    printf("The temperature is %i.\n", temperature);
    return 0;
}
Listing 2.12 The conditional.m program.
```