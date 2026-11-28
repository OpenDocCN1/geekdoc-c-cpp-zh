# Program 9-8 (continued)

```
99 int CodeMaker::findIt (char A[], int size, char value)
100 {
101    int index = 0;
102    int position = -1;
103    bool found = false;
104
105    while (index < size && !found)
106    {
107       if (A[index] == value)      // If the value is found
108       {
109          found = true;            // Set the flag
110          position = index;        // Record the value's subscript
111       }
112       index++;                    // Go to the next element
113    }
114    return position;               // Return the position, or -1
115 }
116
117 /*****************************************************************
118  *                     main                                     *
119  * The client "program" that uses the CodeMaker class.          *
120 ******************************************************************/
121 int main()
122 {
123    string originalText, secretCode, finalText;
124    CodeMaker myCoder;
125
126    // Get text from the user
127    cout << "Enter the message to be encoded.\n";
128    getline(cin, originalText);
129
130    // Send the text to be encoded and display the result
131    secretCode = myCoder.encode(originalText);
132    cout << "\nHere is the encoded message\n" << secretCode << endl;
133
134    // Send the encoded text back to be decoded
135    // and display the result
136    finalText = myCoder.decode(secretCode);
137    cout << "\nHere is the decoded message\n" << finalText << endl;
138
139    return 0;
140 }
```

# Program Output with Example Input Shown in Bold

Enter the message to be encoded.
I can write a secret message.[Enter]

Here is the encoded message.
xH43DfHY|yL[H3HJ[4|L|H=[JJ39|f

Here is the decoded message.
I can write a secret message.