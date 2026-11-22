# Using the do...while Loop

One more popular loop that Objective-C offers is the do...while loop. Like the while loop, this loop keeps executing its body while a certain condition is true, but unlike the while loop, it checks its condition after the loop's body executes. The do...while loop has this format:

```
do
{
    body
} while(condition);
```

The do...while loop executes its body and then checks the condition expression: it it's true, the loop executes again. When the condition is tested and turns out to be false, the loop stops executing.

Why do you need the do...while loop in addition to the while loop? You typically use a do...while loop when the loop condition is set for the first time within the loop: for example, if you're reading from a file and terminating the loop at the end of the file, you need to try to read from the file at least once to see if the file contains any data for you to read before the loop is terminated.

Here's an example that displays the message “You’ll see this five times.” This time, a do...while loop was used:

```
#include <stdio.h>

int main(void)
{
    int loop_index = 0;

    do {
        printf(
        "You'll see this five times.\n");
        loop_index++;
    } while (loop_index < 5);

    return 0;
}
```