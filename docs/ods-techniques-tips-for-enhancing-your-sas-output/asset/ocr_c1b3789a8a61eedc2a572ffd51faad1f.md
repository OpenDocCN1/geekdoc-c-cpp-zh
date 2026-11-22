| Obs | Name | Sex | Age | Height | Weight |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |
| 4 | Carol | F | 14 | 62.8 | 102.5 |
| 5 | Henry | M | 14 | 63.5 | 102.5 |
| 6 | James | M | 12 | 57.3 | 83.0 |
| 7 | Jane | F | 12 | 59.8 | 84.5 |
| 8 | Janet | F | 15 | 62.5 | 112.5 |
| 9 | Jeffrey | M | 13 | 62.5 | 84.0 |
| 10 | John | M | 12 | 59.0 | 99.5 |
| 11 | Joyce | F | 11 | 51.3 | 50.5 |
| 12 | Judy | F | 14 | 64.3 | 90.0 |

# Using Gradients Backgrounds

Gradients are still a bit of a moving target since, at the time of this writing, they still haven't reached the recommendation state in the W3C. Because of this, most browsers don't support the W3C documented gradient property values yet. In addition, since ODS HTML5 avoids browser specific code; only ODS HTML4 supports gradient backgrounds at this time.

Gradients are specified in the BACKGROUNDIMAGE style attribute. There are essentially two types of gradients: linear and radial. Radial gradients are more complex and less common, so they won't be covered in this tip. The syntax for linear gradients is the following:

```
linear-gradient([ angle,] color-stop[, color-stop]+ )
```

The angle is a numeric such as 45deg, 60deg, etc., or a combination of keywords left/right and top/bottom indicating the starting point of the gradient. Color stops are colors paired with an optional dimension (typically a percentage) that indicates the position of that color in the gradient.

Here is an example that applies a gradient background to all Header and RowHeader areas in a report.

```
PROC TEMPLATE;
DEFINE STYLE MyStyle;
```