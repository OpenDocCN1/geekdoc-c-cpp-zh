# LISTING 1.1 The Full Text of Motto.cpp.

```
1: #include <iostream>
2:
3: int main()
4: {
5:     std::cout << "Solidum petit in profundis!\n";
6:     return 0;
7: }
```

The point of this project is to become familiar with the steps of creating a C++ program. If you are confused by what each line is doing, don't panic—you'll begin to discover what's going on here during Hour 2, "Organizing the Parts of a Program."

After you save the file, it needs to be compiled and linked. If you're using GCC, the following command accomplishes both tasks:

```
g++ Motto.cpp -o Motto.exe
```

This command tells the C++ compiler to compile the file named Motto.cpp and link it into an executable program named Motto.exe. If it compiles successfully, no message is displayed. The compiler says something only if there's a problem, displaying an error message and the line (or lines) where the error appeared.

If you get a compiler error, recheck the program line by line. Make sure that all the punctuation is included, particularly the semicolons at the end of lines 5 and 6.

After fixing any potential problems, try the compiler again. If you continue to experience problems and can't find the cause, you can download a copy of this program from the book's website at http://cplusplus.cadenhead.org. Go to the Hour 1 page.

When the program has been compiled properly, you can run Motto.exe like any other program on your computer: Type its name, Motto.exe, as a command and press Enter.

The Motto program displays the following output:

Solidum petit in profundis!

This is the motto of Aarhus University, a public school with 38,000 students in Aarhus, Denmark, and the kingdom's second-largest university. The motto is Latin for "Seek a firm footing in the depths."

Aarhus alumni include Danish Queen Margrethe II, Nobel laureate chemist Jens Christian Skou, Crown Prince Fredrik, and some guy named Bjarne Stroustrup.