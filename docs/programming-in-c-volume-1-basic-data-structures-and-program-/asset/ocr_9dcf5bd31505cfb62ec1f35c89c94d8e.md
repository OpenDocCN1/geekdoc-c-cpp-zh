In test case 1, we add spaces in input characters abc. As a result, values of variable ch2 and ch3 on line 8 are not as expected. The root cause is that spaces in input are also characters. The program ended after we typed abc, as `scanf` on line 9 tried to read contents left by variables on line 8. Type specifiers of variable n and n are both integer type, thus they don't accept character input. Hence, `scanf` on line 30 read the last character `c` in the test result.

In test case 3, we add a newline after number 28. In this case, it is no longer possible to ensure case 4 due to the similar fact that newline is also read as a character.

Test case 5 shows the correct input that produces expected result.

When using consecutive `scanf`s, we should be careful as the current input data may affect the following input statements.

# Knowledge `scanf` and buffer

Because people type characters on the keyboard much slower than a CPU processes them, a storage block (called a buffer) that collects and stores keyboard input temporarily is designed in the system to reduce CPU's time of waiting. ASCII values of characters we type are stored in the buffer, and the CPU fetches characters that comply with the format specified by input function from the buffer in one go when a newline is input. The remaining characters are still stored in the buffer.

As all input functions share the buffer, errors may occur when input includes both integers and characters. Suppose the current input is an integer, if we don't know whether the next one is a character, it is recommended to add while(getchar() != '\n') continue; Use font for code. which clears the buffer.

# Example 4.14 Example of formatted input function: string input

Use `scanf` to read a sequence of characters. The program is given in Figure 4.30.

```
#include <stdio.h>
int main(void)
{
    char str[80];
    scanf("%8s",str);
    printf("%s",str);
    return 0;
}
```

Figure 4.30: String input.