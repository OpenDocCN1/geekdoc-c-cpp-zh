
Find the problem and fix it! This is a point where asking for help from a more experienced person is sensible, but be sure to understand what you are shown so that you can do it all by yourself before proceeding further.

[5] By now, you have probably encountered some errors and had to correct them. Now is the time to get a bit better acquainted with your compiler's error-detection and error-reporting facilities! Try the eight programs from §1.3 to see how your programming environment reacts. Think of at least five more errors you might have made typing in your program (e.g., leave the Caps Lock key on while typing a word, or type a comma instead of a semicolon) and try each to see what happens when you try to compile and run those versions.

## Review

The basic idea of these review questions is to give you a chance to see if you have noticed and understood the key points of the chapter. You may have to refer back to the text to answer a question; that's normal and expected. You may have to reread whole sections; that too is normal and expected. However, if you have to reread the whole chapter or have problems with every review question, you should consider whether your style of learning is effective. Are you reading too fast? Did you follow some of the “Try this” suggestions? Should you study with a friend so that you can discuss problems with the explanations in the text?

- [1] What is the purpose of the “Hello, World!” program?
- [2] Name the four parts of a function.
- [3] Name a function that must appear in every C++ program.
- [4] In the “Hello, World!” program, what is the purpose of the line return 0;?
- [5] What is the purpose of the compiler?
- [6] What is the purpose of the import statement?
- [7] What is the purpose of the #include directive?
- [8] What does a .cpp suffix at the end of a file name signify in C++?
- [9] What does the linker do for your program?
- [10] What is the difference between a source file and an object file?
- [11] What is an executable?
- [12] What is an IDE and what does it do for you?
- [13] How do you get a compiled program to run?
- [14] What is a comment?
- [15] What is the purpose of a drill?
- [16] If you understand everything in the textbook, why is it necessary to practice?

Most review questions have a clear answer in the chapter in which they appear. However, we do occasionally include questions to remind you of relevant information from other chapters and sometimes even relating to the world outside this book. We consider that fair; there is more to writing good software and thinking about the implications of doing so than fits into an individual chapter or book.

## Terms

These terms present the basic vocabulary of programming and of C++. If you want to understand what people say about programming topics and to articulate your own ideas, you should know what each means.

| // | executable | main() | << |
|---|---|---|---|
| function | object code | C++ | header file |
| output | comment | IDE | program |
| compiler | import | source code | compile-time |
| error | library | statement | cout |
| linker | module | #include | std |
| command line | bug | debugging | |

You might like to gradually develop a glossary written in your own words. You can do that by repeating exercise 5 below for each chapter.

## Exercises

We list drills separately from exercises; always complete the chapter drill before attempting an exercise. Doing so will save you time.

- [1] Change the program to output the two lines
  Hello, programming!
  Here we go!

- [2] Expanding on what you have learned, write a program that lists the instructions for a computer to find the upstairs bathroom, discussed in §1.1. Can you think of any more steps that a person would assume, but that a computer would not? Add them to your list. This is a good start in “thinking like a computer.” Warning: For most people, “go to the bathroom” is a perfectly adequate instruction. For someone with no experience with houses or bathrooms (imagine a stone-age person, somehow transported into your dining room) the list of necessary instructions could be very long. Please don’t use more than a page. For the benefit of the reader, you may add a short description of the layout of the house you are imagining.

- [3] Write a description of how to get from the front door of your dorm room, apartment, house, whatever, to the door of your classroom (assuming you are attending some school; if you are not, pick another target). Have a friend try to follow the instructions and annotate them with improvements as he or she goes along. To keep friends, it may be a good idea to “field test” these instructions yourself before giving them to a friend.

- [4] Find a good cookbook. Read the instructions for baking blueberry muffins (if you are in a country where “blueberry muffins” is a strange, exotic dish, use a more familiar dish instead). Please note that with a bit of help and instruction, most of the people in the world can bake delicious blueberry muffins. It is not considered advanced or difficult fine cooking. However, for the author, few exercises in this book are as difficult as this one. It is amazing what you can do with a bit of practice.
  - Rewrite those instructions so that each individual action is in its own numbered paragraph. Be careful to list all ingredients and all kitchen utensils used at each step. Be careful about crucial details, such as the desired oven temperature, preheating the oven, the preparation of the muffin pan, the way to time the cooking, and the need to protect your hands when removing the muffins from the oven.
  - Consider those instructions from the point of view of a cooking novice (if you are not one, get help from a friend who does not know how to cook). Fill in the steps that the book’s author (almost certainly an experienced cook) left out for being obvious.
  - Build a glossary of terms used. (What’s a muffin pan? What does preheating do? What do you mean by “oven”?)
  - Now bake some muffins and enjoy your results.

- [5] Write a definition for each of the terms from “Terms.” First try to see if you can do it without looking at the chapter (not likely), then look through the chapter to find definitions. You might find the difference between your first attempt and the book’s version interesting. You might consult some suitable online glossary, such as www.stroustrup.com/glossary.html. By writing your own definition before looking it up, you reinforce the learning you achieved through your reading. If you have to re-read a section to form a definition, that just helps you to understand. Feel free to use your own words for the definitions and make the definitions as detailed as you think reasonable. Often, an example after the main definition will be helpful. You may like to store the definitions in a file so that you can add to them from the “Terms” sections of later chapters.

## Postscript

What’s so important about the “Hello, World!” program? Its purpose is to get us acquainted with the basic tools of programming. We tend to do an extremely simple example, such as “Hello, World!” whenever we approach a new tool. That way, we separate our learning into two parts: first we learn the basics of our tools with a trivial program, and later we learn about more complicated programs without being distracted by our tools. Learning the tools and the language simultaneously is far harder than doing first one and then the other. This approach to simplifying learning a complex task by breaking it into a series of small (and more manageable) steps is not limited to programming and computers. It is common and useful in most areas of life, especially in those that involve some practical skill.

## Objects, Types, and Values

> Fortune favors the prepared mind.
> – Louis Pasteur

This chapter introduces the basics of storing and using data in a program. To do so, we first concentrate on reading in data from the keyboard. After establishing the fundamental notions of objects, types, values, and variables, we introduce several operators and give many examples of use of variables of types char, int, double, and string.

- §2.1 Input
- §2.2 Variables
- §2.3 Input and type
- §2.4 Operations and operators
- §2.5 Assignment and initialization
- An example: detect repeated words; Composite assignment operators; An example: find repeated words
- §2.6 Names
- §2.7 Types and objects
- §2.8 Type safety
- §2.9 Conversions
- §2.10 Type deduction: auto
