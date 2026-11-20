```
public static void DrawWord(char c, float scale, Vector3 position, Color color)
{
    Vector3[] lines = ToVectorArray(c);
    for (int i = 1; i < lines.Length; i++)
    {
        Vector3 start = (lines[i - 1] * scale);
        start.x *= spacing;
        Vector3 end = (lines[i] * scale);
        end.x *= spacing;
        Debug.DrawLine(start + position, end + position, color);
    }
}
```

In the above code, the function DrawWord() accepts a char c, as well as a scale, position, and color. This then asks for the lines to draw using the ToVectorArray function. Once the vectors are assigned to the array called lines, the for() loop iterates through each line segment.

The char type is short for character. A char is a single character in a string. Rather, a string is an array of chars. Chars can be only letters, numbers, or symbols; when we use "hello", we are assembling chars to make a word.

For readability, we create a start and an end Vector3 in the for loop. This takes the previous Vector3 and assigns that to start. An important, yet somewhat not-so-obvious, step here is to start the loop with int i = 1; rather than 0. The start of the line begins with lines [i-1] that means that if the loop begins with i = 0;, the first line point will be lines [-1] that would give us an index out of range error. Remember that an array always starts at 0.

This function isn't only meant to draw a single letter. Instead, we'll write another version of the exact same function with the following code:

```
public static void DrawWord(string word, float scale, Vector3 position, Color color)
{
    //convert to uppercase first
    string uletters = word.ToUpper();
    char[] letters = uletters.ToCharArray();
    if (letters.Length > 0)
    {
        for (int i = 0; i < letters.Length; i++)
        {
            float offset = (i * scale);
            Vector3 offsetPosition = new Vector3()
            {
                x = position.x + offset,
                y = position.y,
                z = position.z
            };
            DrawWord(letters[i], scale, offsetPosition, color);
        }
    }
}
```

This version of the same function does a couple of things. First, we change the function's signature, which means that rather than char c as the first parameter, we use string word instead. This changes the signature in such a way that this DrawWord() function is now an overloaded version of the first DrawWord() function. We should convert string word into upper case. This conversion to upper case