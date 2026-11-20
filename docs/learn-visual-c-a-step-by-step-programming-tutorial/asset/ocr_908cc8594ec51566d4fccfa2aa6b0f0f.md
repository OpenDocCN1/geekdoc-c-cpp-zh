# Building Data Lines

Code similar to that used to parse, or break up, a line of data can also be used to build a line of data that can then be used in a control such as a text area or written to a sequential file. A primary application for such lines is to write precisely formatted data files. It allows left justification, centering and right justification of values. It also allows positioning data in any ‘column’ desired.

You might think you could just directly modify the contents of some string variable to accomplish this task. Unfortunately, string variables in Visual C# are immutable – they cannot be modified directly. We take another approach. We will build the data line as an array of characters. Then, we will convert that array to a string for output. We will build a couple of general methods that help in building data lines.

A first step in building data lines is to choose the maximum number of characters that will be in each line. This length is usually established by the width of a displaying control or the width of a printed page (we’ll look at this in Chapter 10). Once this maximum width is selected, each line is initialized as a blank string of that length. We will use a general method to initialize such a string to all blank spaces. The method (BlankLine) is: public string BlankLine(int n)

```
{
    string s = "";
    for (int i = 0; i < n; i++)
    {
        s += " ";
    }
    return (s);
}
```

The method simply concatenates n spaces to form a returned string variable s. Hence, to initialize a string variable myLine to n spaces, you use: myLine = BlankLine(n);

Once the blank line is established, the spaces are replaced with specified substrings at specific locations. We create a general method (MidLine) to accomplish this task: public string MidLine(string string1, string string2, int p)

```
{
    string s = "";
    // convert big string to character array
    char[] sArray = string2.ToCharArray();
    // put string1 in string2
    for (int i = p; i < p + string1.Length; i++)
    {
        sArray[i] = string1[i - p];
    }
    // put array in string variable
```