```
```
intFontSize = 9;
urNotepad.GetValue(strNotepadCE + @"\" + strFont,
strSize,
ref intFontSize);
```
```

```
```
intFontStyle = (int)FontStyle.Regular;
urNotepad.GetValue(strNotepadCE + @"\" + strFont,
strStyle,
ref intFontStyle);
```
```

```
```
textInput.Font =
new Font(strFontName,
intFontSize,
(FontInt, intFontStyle));
```
```

```
```
// Read Option information, if any, from the registry.
// Set the properties from that information, or use
// default values if no info is in the registry.
bool boolTemp;
int intTemp;
```
```

```
```
// .Menu is either menuMain or null.
boolTemp = true;
urNotepad.GetValue(strNotepadCE + @"\" + strOptions,
strMenu,
ref boolTemp);
this.Menu = boolTemp ? this.menuMain : null;
```
```

```
```
// .Controls either contains
// tbarCommands or it doesn't.
boolTemp = true;
urNotepad.GetValue(strNotepadCE + @"\" + strOptions,
strToolBar,
ref boolTemp);
```
```

```
```
if ( boolTemp )
{
if ( !this.Controls.Contains(this.tbarCommands) )
{
this.Controls.Add(this.tbarCommands);
}
}
else
{
if ( this.Controls.Contains(this.tbarCommands) )
{
this.Controls.Remove(this.tbarCommands);
}
}
```
```

```
```
// .ScrollBars
intTemp = (int)ScrollBars.Both;
```
```