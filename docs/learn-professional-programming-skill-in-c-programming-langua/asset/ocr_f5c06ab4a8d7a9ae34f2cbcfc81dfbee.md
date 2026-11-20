| DT_LEFT | This constant value of the text format is used to align a string in the left side of the target Rectangle. |
| DT_RIGHT | This constant value of the text format is used to align a string in the right side of the target Rectangle. |
| DT_SINGLELINE | This constant value of the text format is used to align a string on a single line. |
| DT_TOP | This constant value of the text format is used to align a string in the top position of the target Rectangle. |
| DT_VCENTER | This constant value of the text format is used to align a string in the center of the target Rectangle vertically. |

# The RECT Structure

The RECT structure defines a rectangle. Following is the general declaration of the RECT structure:

```
typedef struct RECT
{
    LONG Initial-Horizontal;
    LONG Initial-Vertical;
    LONG Final-Horizontal;
    LONG Final-Vertical;
} RECT, *PRECT;
```

The RECT structure has four members or attributes such as Initial-Horizontal, Initial-Vertical, Final-Horizontal, and Final-Vertical. All the four attributes or members of the RECT structure are long integer variables. The first and second parameters Initial-Horizontal and Initial-Vertical indicate the initial x-coordinates and initial y-coordinates of the rectangle respectively and they create the upper-left corner of the rectangle. The third and fourth parameters Final-Horizontal and Final-Vertical indicate the final x-coordinates and final y-coordinates of the rectangle respectively and they create the lower-right corner of the rectangle.