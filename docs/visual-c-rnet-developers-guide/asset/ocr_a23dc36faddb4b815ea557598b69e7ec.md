```
for (iCount = 1; iCount <= iSpaces; iCount++)
{
    Console::Write(" ");
}
Console::Write(cValue);

// Compensate for odd sized strings, then complete the side.
if ((strlen(cValue) % 2) == 1)
{
    iSpaces--;
}
for (iCount = 1; iCount <= iSpaces; iCount++)
{
    Console::Write(" ");
}
Console::Write(S"\x2551");
```

```
// Draw the bottom of the box.
Console::Write(S"\x255A");
for (iCount = 1; iCount <= 78; iCount++)
{
    Console::Write(S"\x2550");
}
Console::Write(S"\x255D\n");
}
```

```
int main(int argc, char** argv)
{
    CString cName;     // Name of person typed at command line.
    CString cLocale;   // Program execution location.
    CTime  oMyTime;    // A time object.
    CString cDate;     // String used to hold time and date.
    CDrawBox oMyDraw;  // Special text display.

    // See if we have enough command line arguments.
    if (argc != 2)
    {
        Console::WriteLine("Type the program name followed by your
name.\n");
```