| Name (Line) | Storage Class | Scope | Linkage | Initial Value |
|---|---|---|---|---|
| b, c (4) | auto | 5–11, 16–23 | none | Note b |
| d (4) | auto | 6–8, 17, 23 | none | garbage |
| e (4) | auto | 6–8, 17–23 | none | 1 |
| d (9) | auto | 9–11, 16 | none | garbage |
| e, w (9) | auto | 9–16 | none | garbage |
| b, c, d (12) | auto | 12–15 | none | garbage |
| y (12) | static | 13–15 | none | 2 |
| a, d, x (19) | register | 19–22 | none | garbage |
| y (19) | static | 20–22 | external | Note a |
| y (24) | static | 24–31 | internal | zero |
| func2 (26) | – | 26–31 | external | – |
| a (26) | auto | 27–31 | none | Note b |
| y (28) | static | 28–31 | Note c | see y (24) |
| z (29) | static | 29–31 | none | zero |

Note a:
If the variable is not initialized in any other declaration, it will have an initial value of zero.

Note b:
The initial value of a function parameter is the argument that was passed when the function was called.

Note c:
The extern keyword doesn't change the linkage of y that was declared in line 24.