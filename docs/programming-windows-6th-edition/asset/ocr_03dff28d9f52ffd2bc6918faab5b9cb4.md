```
```csharp
public void GetPositionFromIndex(int index, out int line, out int col)
{
    if (index > Text.Length)
    {
        line = col = -1;
        return;
    }

    line = col = 0;
    bool justFoundEol = false;

    for (int i = 0; i < index; i++)
    {
        if (Text[i] == '\r' || Text[i] == '\n')
        {
            if (!justFoundEol)
            {
                line++;
            }

            col = 0;
            justFoundEol = true;
        }
        else
        {
            col++;
            justFoundEol = false;
        }
    }

    return;
}
}
```
```

The class intercepts the OnKeyDown method to determine if the Tab key is being pressed. If that's the case, it inserts blanks into the Text object so that the cursor moves to a text column that is an integral multiple of the TabSpaces property. This calculation requires knowing the character position of the cursor on the current line. To obtain this information, it uses the GetPositionFromIndex method also defined in this class. This method is public and is also used by XamlCruncher to display the current position of the cursor and the current selection (if any).

Another property—not backed by a dependency property—is also defined by TabbableTextBox. This is IsModified, which is set to true whenever a KeyDown event occurs.

Like many programs that deals with documents, XamlCruncher keeps track if the text file has changed since the last save. If the user initiates an operation to create a new file or open an existing file, and the current document is in a modified state, the program asks if the user wants to save that document.

Often this logic occurs entirely external to the TextBox control. The program sets an IsModified flag to true when a new file is loaded or the file is saved and to false on receipt of a TextChanged event. However, the TextChanged event is fired when the Text property of the TextBox is set programmatically, so even if the TextBox is being set to a newly loaded file, the TextChanged event is