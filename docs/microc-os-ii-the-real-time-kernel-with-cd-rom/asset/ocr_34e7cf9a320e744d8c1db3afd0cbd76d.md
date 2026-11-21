# A.13 Structures and Unions

Structures are typedef, where allows a single name to represent the structure. The structure type is declared using all uppercase characters with underscore characters used to separate words.

```
typedef struct line {
    int LineStartX;
    int LineStartY;
    int LineEndX;
    int LineEndY;
    int LineColor;
} LINE;
```

```
typedef struct point {
    int PointPosX;
    int PointPosY;
    int PointColor;
} POINT;
```

Structure members start with the same prefix (as shown in the examples above). Member names should start with the name of the structure type (or a portion of it), which makes it clear when pointers are used to reference members of a structure, such as

```
p->LineColor;
```

# A.14 Bibliography

+   Babich, Wayne A.
+   Software Configuration Management
+   Reading, Massachusetts
+   Addison-Wesley Publishing Company. 1986
+   ISBN 0-201-10161-0

+   Long, David W. and Christopher P. Duff
+   A Survey of Processes Used in the Development of Firmware for a Multiprocessor Embedded System
+   Hewlett-Packard Journal, October 1993, p.59-65

+   McConnell, Steve
+   Code Complete
+   Redmond, Washington
+   Microsoft Press, 1993
+   ISBN 1-55615-484-4