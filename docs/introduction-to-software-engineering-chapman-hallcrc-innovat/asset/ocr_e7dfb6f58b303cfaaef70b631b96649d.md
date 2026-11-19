# Example 5.5: A Portion of the Java in Our Project Showing the Coding Standards

```
import java.rmi.*;
import java.rmi.server.*;
import COM.stevesoft.pat.*;
import java.util.*;
import java.io.*;
import java.lang.*;
public class SoftwareEval
{
// SOME SOURCE CODE OMITTED HERE
// start class actions-----------------------------------------
// check for class definition
lineCom.search(line);
if(classDec.search(line) && !commentFlag &&
!classDec.search(lineCom.right())) {
s[]|total_classes++;
isClass = true;
if(s[i].filetype.equals("C"))
}
// SOME SOURCE CODE OMITTED HERE
s[i].filetype = "C++";
// SOME SOURCE CODE OMITTED HERE
}
}
```

One other example is of sufficient importance to devote space to it in this book: the interface between two high-level software components and the need for exception handling. We illustrate the interface between two such subsystems in Example 5.6. (This interface uses the Java language).

These three code samples are indicative of the coding standards used in our project. The code given in Examples 5.4, 5.5, and 5.6 also illustrates the naming conventions used in our software system. It should be pointed out, however, that the software tools used as part of our system probably used different coding and naming standards. Assuming that they work properly, it does not make sense to recode these existing software utilities just to meet our coding or naming standards. We are trying to make the software development process more efficient