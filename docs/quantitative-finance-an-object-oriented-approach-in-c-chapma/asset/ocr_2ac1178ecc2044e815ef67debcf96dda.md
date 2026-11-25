# A brief review of the C++ programming language

The purpose of this chapter is to introduce to the reader the elements of the C++ programming language used throughout the book. In order to keep the book as self-contained as possible, the key features of the language are briefly discussed. However, readers without prior exposure to C++ may wish to supplement this chapter by consulting one of the many excellent textbooks, such as Shtern (2000), or the book on C++ by its inventor, Bjarne Stroustrup,¹ Readers already familiar with C++ can safely skip this chapter. All the C++ source code discussed in this and in subsequent chapters is available for download from the website for this book, at http://www.schlogl.com/QF.

# 1.1 Getting started

The canonical way to introduce a programming language is to present a “Hello World” program, which can then be modified to try out various elements of the language. Consider Listing 1.1. The C++ statement, which displays the “Hello World!” message on the screen, is

```
cout << "Hello World!" << endl;
```

This is done by pushing “Hello World!” to the standard output stream cout, followed by an end-of-line marker endl. A C++ program statement ends with a semicolon.

The body of our C++ program is contained in the function

```
int main (int argc, char *argv[])
```

Essentially, this is the function called by the operating system when the program is invoked.

Comments can be included in the source code in two ways: Anything to the right of a double forward slash (//) is ignored by the compiler, and sections of the source file delimited by /* and */ (i.e. multiline comments) are also ignored.²

The functionality, which allows us to write “Hello World!” to the standard

¹ See e.g. Stroustrup (1997).
² The particular format of the multiline comment at the top of the listing allows the use of Doxygen, a tool for the automatic generation of program documentation from C++ source code. This tool is discussed in Appendix B.