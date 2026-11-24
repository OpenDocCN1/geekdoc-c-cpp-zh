Note: The result of promoting a **char** to an **int** is compiler dependent. Some compilers treat **char** as **unsigned char**, so promotion always yields a nonnegative integer. With other compilers, **char** means signed **char**, so promotion of a negative value yields a negative integer.

The note at the bottom of the table suggests a potential problem if you are trying to write a portable C++ program. If you use the **char** type only to store character data, there is no problem. C++ guarantees that each character in a machine's character set (such as ASCII) is represented as a nonnegative value. Using character data, promotion from **char** to **int** gives the same result on any machine with any compiler.

If you try to save memory by using the **char** type for manipulating small signed integers, however, then promotion of these values to the **int** type can produce different results on different machines! That is, one machine may promote negative **char** values to negative **int** values, whereas the same program on another machine might promote negative **char** values to positive **int** values. The moral to this is: Unless you are squeezed to the limit for memory space, do not use **char** to manipulate small signed numbers; use **char** only to store character data.

# QUICK CHECK

![](bbox=[0.46, 0.58, 0.54, 0.63])

+   7.6.1 What is the value of y and z after executing the following statements? (p. 325)
+   
+   ```
+   int x = 5;
+   int y = ++x;
+   int z = x++;
+   ```

+   7.6.2 Give an example of a common problem associated with assignment expressions. (p. 325)

+   7.6.4 What is the difference between the && operator and the & operator? (pp. 325–326)