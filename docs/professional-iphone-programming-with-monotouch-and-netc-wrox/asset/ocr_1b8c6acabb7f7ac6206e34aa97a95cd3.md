| TYPE | DESCRIPTION |
|---|---|
| Disclosure | Simple grey > arrow usually used to indicate that touching this cell results in some sort of navigation. |
| DetailDisclosure | Blue circle with small white > arrow, which indicates that touching this accessory has a *different behavior* than touching the rest of the cell. |

# Changing the Cell Layout

The table would be fairly uninspiring if you could not include some additional text or images in each cell. Four predefined layouts are available (see Table 6-2) that are used by the built-in applications.

# TABLE 6-2: UITableViewCellStyle Options

| STYLE | DESCRIPTION |
|---|---|
| Default | Shows a single black TextLabel and an optional image on the left of the text. Does not support DetailTextLabel. This style is used in the iPod application. |
| Subtitle | Displays two left-aligned fields: TextLabel uses larger black text; DetailTextLabel uses smaller grey text. An image can optionally be added to the left of both labels. This style is used in the iPod application. |
| Value1 | TextLabel is smaller than the Default, right-aligned and blue. DetailTextLabel is left-aligned and black. It doesn't support an image. This style is used in the Contacts list. |
| Value2 | TextLabel is left-aligned black text. DetailTextLabel is right-aligned blue text. It doesn't support an image. This style is used in the Settings application. |

> > When using these styles do not attempt to set unsupported properties (for example, the DetailTextLabel isn't supported by Default; and the ImageView isn't supported by Value1) because a null reference exception will result.

The code download folder Tables02 in the code download for this chapter contains seven PNG images (one for each color), and an additional Hex property has been added to the Color class to demonstrate the different styles. Change the instantiation of each UITableViewCell in the GetCell method to use a different style like this:

```
var cell = new UITableViewCell (UITableViewCellStyle.Subtitle,
                                "mycell");
MyColor display = sectionColors[indexPath.Section][indexPath.Row];
cell.TextLabel.Text = displayName;
cell.DetailTextLabel.Text = display.Hex;
cell.ImageView.Image = UIImage.FromFile(display.Name + ".png");
```