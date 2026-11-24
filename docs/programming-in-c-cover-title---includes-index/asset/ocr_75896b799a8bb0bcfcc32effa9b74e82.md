73. The output of the following program file ques73.c, if executed from the command line as ques73I2, is
main(int argc, char *argv[])
{
    char str[10];
    strcpy(str,argv[1]);
    strcpy(str,argv[2]);
    printf("%s",str);
}
a. 1
b. 2
c. 12
d. None of these

74. The output of the following program file ques74.c, if executed from the command line as ques74I2, is
main(int argc, char *argv[])
{
    char str[10];
    strcpy(str,argv[1]);
    strcpy(str,argv[2]);
    printf("%s",str);
}
a. 1
b. 2
c. 12
d. None of these

75. Which of the following is true about argv?
a. It is an array of character pointers
b. It is a pointer to an array of character pointers
c. It is an array of characters
d. None of these

# Outputs and Explanations to Code Snippets

16. Strings
Strings *argv[]
Explanation:
As the character array str1 is initialized with the character string literal constant, str1[7] will be a null character. However, as the character array str2 is initialized with a list of characters, i. e., 'S', 't', 'r', 'i', 'n', 'g', 's', no terminating null character is placed in it. Hence, the puts function while printing str2 gives garbage as it prints from the memory location pointed to by its argument till the terminating null character is encountered.

17. Strings
Explanation:
The for loop is used to print the elements of character array str1 by one. The loop terminates when the value of i becomes 7 and str1[i] evaluates to 0 (i.e. the ASCII value of null character). for(i=strlen(str1)-i) is equivalent to writing for(i=strlen(str1)-i=0;i++).

18. 12
Explanation:
'\n' is a character constant and characters take one byte in the memory. "\n" is a string literal constant and string literal constants are terminated by a null character, i.e. '\0'. So "\n" is actually made up of two characters, i.e. '\n' and '\0'. Hence, sizeof("\n") comes out to be 2.