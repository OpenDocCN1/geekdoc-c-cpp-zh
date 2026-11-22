+   1. We can add an integer value to a pointer.
+   2. We can subtract an integer value from a pointer.
+   3. We can compare two pointers if they point to the elements of the same array.
+   4. We can subtract one pointer from another pointer if both point to the same array.
+   5. We can assign one pointer to another pointer provided both are of same type.

But the following operations are not possible:

+   1. Addition of two pointers
+   2. Subtraction of one pointer from another pointer when they do not point to the same array.
+   3. Multiplication of two pointers
+   4. Division of one pointer by another pointer

Suppose p is a pointer variable to integer type. The pointer variable p can be subjected to the following operations:

+   1. We can increment it using increment operator ++.
+      Suppose the address stored in p initially is 100. After the statement p++; is executed, the content in p gets incremented by 2, the size of int type. So it becomes 102.
+   2. We can decrement it using decrement operator --.
+      Suppose the address stored in p initially is 100. After the statement p--; is executed, the content in p gets decremented by 2, the size of int type. So it becomes 98.
+      In general, if a pointer variable is incremented using ++, it gets incremented by the size of its data type, i.e., a char pointer gets incremented by 1, the size of char type. A float pointer gets incremented by 4, the size of float data type. In the case of decrement operator, a pointer variable gets decremented by the size of its data type.
+   3. An integer value can be added to it, i.e., p = p + integer value
+      The content of p will now get incremented by the product of integer value and the size of int type.
+   4. An integer value can be subtracted from it, i.e., p = p - integer value
+      The content of p will now get decremented by the product of integer value and the size of int type.

# Program 11.2 To Illustrate the Concept of Pointer Arithmetic

```
#include <iostream.h>
int main(void)
{
 int i, *ip;
 ip = &i;
 cout << "ip = " << ip << "\n";
 ip++;
 cout << "After ip++ ip = " << ip << "\n";
 ip--;
 cout << "After ip-- ip = " << ip << "\n";
}
```