```
// SetConsoleCursorPosition(outHandle,pos));
// draw a horizontal line of a given length
for (int k = 0; k <= currentlength; k++)
{
    cout << "*";
}
}
void clrscr()
{
    COORD coord;
    DWORD written;
    FillConsoleOutputCharacter(outHandle, ' ',
    getConsoleWindowInfo(outHandle), coord,
    &written);
    FillConsoleOutputAttribute(outHandle,
    getConsoleWindowInfo(outHandle), coord,
    &written);
    SetConsoleCursorPosition(outHandle, coord);
}
// set the color attribute for the box
void textbackground(int color)
{
    // make the lines that make up the box
    for (int x = 0; x <= height; x++)
    {
        SetConsoleCursorPosition(outHandle, pos);
        for (int y = 0; y <= width; y++)
        {
            cout << "*";
        }
        cout << endl;
    }
    // set normal text attribute
    SetConsoleTextAttribute(outHandle, 7);
}
```