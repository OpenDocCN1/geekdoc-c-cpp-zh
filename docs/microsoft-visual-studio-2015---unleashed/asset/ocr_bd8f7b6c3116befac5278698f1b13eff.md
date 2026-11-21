```
BorderSelectedColor.Background = brush;
```

```
//Display the RGB values
string rgb = color.R.ToString() + ", "
+ color.G.ToString() + ", "
+ color.B.ToString();
TextBlockRGB.Text = rgb;
```

```
}
```

```
/// <summary>
/// Display the VB or C# code to implement the
/// provided color
/// </summary>
/// <param name="color">The color to implement</param>
/// <param name="isVB">True to generate VB; false
/// for C#</param>
private void DisplayCode(Color color, bool isVB)
```

```
{
```

```
string code = "";
```