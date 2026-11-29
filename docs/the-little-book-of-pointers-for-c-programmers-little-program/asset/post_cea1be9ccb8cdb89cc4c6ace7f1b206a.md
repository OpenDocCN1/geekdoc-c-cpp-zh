
Because that memory is no longer allocated. I freed it when I called free() with the b pointer.

So what happens when I run the code?

Once again, this is unpredictable. It may cause different problems with different compilers and it could also depend on what else you've done elsewhere in your program that might have some other side effect.

On one occasion when I ran it in Visual Studio, the program printed “c is c” repeatedly. But on a later occasion when I ran the same program, it ran without any (obvious) problems. It printed: “c is hello”. When I ran it in the CodeLite IDE using the GNU C compiler it sometimes ran without any obvious problems but sometimes it got stuck before completing.

When I debugged it in Visual Studio I could see that sometimes, even after freeing b, both b and c still reference a memory location containing the string “hello” which is why the program seems to work correctly. But that’s just sheer luck. Those characters still happen to occupy a deallocated chunk of memory. But there is no guarantee that they will continue to do so. Here I have added some extra code to the problem3() function to illustrate this:

```c
void problem3() {
    char *b, *c;
    char *d;

    b = (char*)malloc(100);
    c = b;
    free(b);
    d = (char*)malloc(100);

    strcpy(c, "hello");
    strcpy(d, "goodbye");
    printf("c is %s\n", c);

}
```

In principle, the memory allocated with d should have no effect at all on memory allocated with b and assigned to c. I am expecting c to point to the string “hello”. In fact, when I run this in Visual Studio, this is what I see:

```
c is goodbye
```

All I can say for sure is that trying to use memory that has been freed is not at all a good thing to do. The end results are impossible to predict, hard to debug, and are never going to be desirable.

## Pointers Out of Scope

Here, I've declared an array of chars which is initialized when the user enters a name:

```c
// CommonProblems
char *problem4() {
    char b[20];
    
    printf("enter your name ... ");
    gets(b);
    return b;
}
```

I return the array and print the returned name:

```c
int main() {
    printf("you typed %s\n", problem4());
    return 0;
}
```

Except it doesn't work:

```
enter your name ... Hw
you typed g*²
```

I entered "Huw" but it shows some mix of meaningless characters. Why? It's due to the fact that the variable b, is local to the function problem4(). It is an array, which is an address, and the return value of the function is that address.

But, as b is a local variable, its data is stored on the stack. Once the function exits the stack is, in effect, cleaned up. The data is not retained for later use. CodeLite with the Gnu compiler is a bit more helpful in this case. It shows me that the function returns null:

```
enter your name ... Hw
you typed (null)
```

At any rate, it doesn't matter whether you see a message showing that null was returned or, as with the Microsoft compiler, some random characters. Either way it's a bug. The variable b references an array whose scope is within the function and *only* within the function in which it is declared.

Even though the array, b, is correctly initialized and the syntax used for returning a pointer to the address of that array is correct, by the time I leave the scope of the function, the array can no longer be accessed. So the pointer returned by the problem4() function is not pointing to a location containing meaningful data – hence the problem.

![](img/5da56a5669fd4a8f8500f652890826b3_153_0.png)

## Terminals and IDEs

If you are using an IDE with a built in Terminal emulator, you may need turn off the option to use the emulator in order to use the standard command prompt. That's because a Terminal emulator may use buffering which will prevent text appearing immediately in the Terminal when you print a string and then prompt the user to enter something. An alternative workaround is to add this line of code prior to printing and reading strings to and from the Terminal:

```c
setbuf(stdout, NULL);
```

If in doubt, just load up your system prompt and run the program directly from that prompt.

## Dereferencing a Null Pointer

A pointer that is set to NULL doesn't point to any usable memory so if I try to use that pointer I will be in deep trouble. Here's a simple example:

```c
// CommonProblems
void problem5() {
    char *b;
    b = (char*)malloc(10);
    b = NULL;
    b[0] = 1;
}
```

Pointer b is assigned NULL. And then I try to assign some data. Again, this may seem easy to spot in a tiny piece of code like this but it is likely to be much harder to spot in a real-world program. Let's see what happens.

When I run this program – boom! It instantly blows up.

![](img/5da56a5669fd4a8f8500f652890826b3_153_1.png)

Some error of this sort should happen with just about all C compilers on desktop computers. Which is good news. Because it means that you will be able to find and fix the problem straight away.

However, if you happen to be programming microcontrollers, without any virtual memory management, the error might not be so obvious. In fact, you may never see the error at all so it will probably be extremely difficult to find and fix.

This error is sometimes called “dereferencing a null pointer”. It is a serious bug and you should take great care that you never do it.

## And Finally ...

You’ve now arrived at the end of the book. In ten chapters, we’ve covered a great many different topics: pointers, addresses, arrays, indirection, allocating and freeing memory, data type alignment, pointer arithmetic, linked lists, stacks, queues, function pointers, deep and shallow copying and more besides.

There are two important things to bear in mind when using pointers:

- 1) Pointers are, really, quite simple things. They are just variables that store numbers. The numbers represent memory locations. Pointers make it possible for us to store and retrieve data stored at those locations.
- 2) Pointers can be used in all sorts of very complicated ways. As I’ve shown in this last chapter, even simple mistakes when using pointers can result in really serious (and often, difficult-to-find) program errors.

In this book, I certainly haven’t shown you *everything* you can do with pointers. For example, there are all sorts of complex data structures that you could create with pointers – branching trees, for instance, instead of linear lists. And there are numerous searching algorithms that can be used to find data items in structures linked using pointers.

The whole “point” of the *Little Book Of Pointers* is not to try to cover all the things pointers can be used for. That would make a very, very long book indeed. And probably a very boring one. In any case, there are lots of books and online tutorials about data structures, file handling, searching and sorting algorithms and so on – all of which may use pointers.

The aim of this book is to explain exactly *how* pointers work. Once you understand that, you should be able to use pointers safely in your own programs. Because you will know how to allocate and free memory, how to create linked data structures and ensure that the pointers they use always refer to – point to – the correct things.

Using pointers correctly is one of the most important skills of a C programmer. A deep understanding of pointers separates a good programmer – that is, a truly *professional* programmer – from a run-of-the-mill programmer, a hobbyist or an amateur.

Once you have studied this book carefully, you will have that skill.

It may, of course, take some time, and some coding practice, until you have really absorbed all this information – until it becomes second nature to you. To do that, take your time to re-read any topics you find especially difficult. Above all, be sure to use the source code from the downloadable archive that accompanies the book.

The best next step – to help you deepen your understanding of pointers – is to modify some of the code examples from the archive. Try rewriting them to, for example, remove not just one but an entire range of elements from a list, or to create stacks that grow downwards instead of upwards.

Once you've done that, you may want to choose your own programming subject – something that interests you. A disk utility, a simple database, a game, or whatever type of programming project you find interesting. And use pointers in that project.

There's no getting away from the fact that using pointers, and using them *well*, is difficult. But now you've completed this book, you've already gone much further to gain a really solid understanding of pointers than the vast majority of programmers. This is a skill that be of tremendous use to you. Thank you for taking the time to study this book. And good luck with your future programming!
