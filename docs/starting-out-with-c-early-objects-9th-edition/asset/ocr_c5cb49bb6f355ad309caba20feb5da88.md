+   10.14 Assume ip is a pointer to an int. Write a statement that will dynamically allocate an array of 500 integers and store its address in ip, then write a statement that will free the memory allocated in the statement you just wrote.
+   10.15 What is a null pointer?
+   10.16 Give an example of a function that correctly returns a pointer.
+   10.17 Give an example of a function that incorrectly returns a pointer.

# 10.11 Pointers to Class Objects and Structures

CONCEPT: Pointers and dynamic memory allocation can be used with class objects and structures.

Declaring a pointer to a class is the same as declaring any other pointer type. For example, if Rectangle is defined as

```
class Rectangle
{
int width, height;
};
```

you can declare a pointer to Rectangle and create a Rectangle object by writing

```
Rectangle *pRect = NULLptr; // Pointer to Rectangle
Rectangle rect; // Rectangle object
```

and you can assign the address of rect to pRect as follows:

```
pRect = &rect;
```

Now suppose that you want to access the members of the Rectangle object through the pointer pRect. Because *pRect is just another way of accessing rect, you might think that the expression

```
*pRect.width
```

will access rect.width, but this is not so. The reason is that the dot selector has higher priority than the * operator, so *pRect.width is equivalent to *(pRect.width). This last expression is a type error. To get it right, you must use parentheses to force the indirection operator * to be applied first, as shown here:

```
(*pRect).width
```

The following statements will correctly set the dimensions of the rectangle to 10 and 20.

```
(*pRect).width = 10;
(*pRect).height = 20;
```

The combined use of parentheses, the indirection operator, and the dot selector to access members of class objects via pointers can result in expressions that are hard to read. To solve this problem, C++ provides the structure pointer operator -> to use when you want to access a member of a class object through a pointer. It consists of a hyphen – and a greater-than symbol > written next to each other to look like an arrow. Using this operator, you can set the dimensions of the rectangle with these statements:

```
pRect->width = 10;
pRect->height = 20;
```