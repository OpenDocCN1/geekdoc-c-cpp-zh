letter count. Therefore, we must pass the array letterCount to the copyText function so that it can pass the array to the function characterCount.

```
void copyText(ifstream& intext, ofstream& outtext, char& ch,
 int list[])
{
 while (ch != '\n') //process the entire line
 {
 outtext << ch; //output the character
 characterCount(ch, list); //call the function
 intdex.get(ch); //read the next character
 //character count
 }
 outtext << ch; //output the newline character
 } //end copyText
```

characterCount This function increments the letter count. To increment the appropriate letter count, it must know what the letter is. Therefore, the characterCount function has two parameters: a char variable and the array to update the letter count. In pseudocode, this function is:

+   a. Convert the letter to uppercase.
+   b. Find the index of the array corresponding to this letter.
+   c. If the index is valid, increment the appropriate count. At this step, we must ensure that the character is a letter. We are counting only letters, so other characters—such as commas, hyphens, and periods—are ignored.

Following this algorithm, the definition of this function is:

```
void characterCount(char ch, int list[])
{
 int index;

 ch = toupper(ch); //Step a

 index = static_cast<int>(ch)
 - static_cast<int>('A'); //Step b

 if (0 <= index && index < 26) //Step c
 list[index]++;
 } //end characterCount
```

writeTotal This function outputs the line count and the letter count. It has three parameters: the output file stream variable, the line count, and the array to output the letter count. The definition of this function is: