```
int f(int size) {
 int a[size]; /* illegal */
 ...
}
```

C does allow arrays without specified size to be parameters to functions (these parameters are essentially pointers—see later in this section):

```
int array_max(int a[], int size){
 int temp; i;
 assert(size > 0);
 temp = a[0];
 for (i = 1; i < size; i++)
 if (a[i] > temp) temp = a[i];
 return temp;
}
```

Note in this code that the size of the array had to be passed as an additional parameter. The size of an array is not part of the array (or of an array type) in C (or C++).

Java takes a rather different approach to arrays. Like C, Java array indexes must be nonnegative integers starting at 0. However, unlike C, Java arrays are always dynamically (heap) allocated. Also, unlike C, in Java the size of an array can be specified completely dynamically, but once specified cannot change unless reallocated. While the size is not part of the array type, the size _is_ part of the information stored when an array is allocated (and is called its **length**). Arrays can also be defined using C-like syntax, or in an alternate form that associates the “array” property more directly with the component type. Figure 8.3 contains an example of some array declarations and array code in Java packaged into a runnable example.

```
import java.io.*;
import java.util.Scanner;

public class ArrayTest{

 static private int array_max(int[] a) { // note location of []
 int temp;
 temp = a[0];
 // length is part of a
 for (int i = 1; i < a.length; i++)
 if (a[i] > temp) temp = a[i];
 return temp;
 }
}
```

Figure 8.3 A Java program demonstrating the use of arrays (continues)