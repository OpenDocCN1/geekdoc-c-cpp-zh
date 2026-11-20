
so it's ok if they are slower than usual.

In many real world programs, error handling plays a major role in the time it takes to develop products, so you will start to see and hear more about exceptions as you advance past the basics that we've covered in this book.

## Chapter 32: Final Thoughts

You've now learned a great deal about C++, but your journey is not at an end. In truth, you are really at the beginning of a lifetime of learning about programming. You now have the tools to write many interesting, sophisticated programs. The next step is to start doing it: build complex systems and practice implementing algorithms and data structures. There is more to programming than the language you are using—there are questions about how to design programs, how to design algorithms, how to design the user interface, what libraries you should use, how to organize a team of programmers, and even how to figure out what to build in the first place. In other words, there is a lot of **software engineering** to be done. This book has of course touched on some of these areas, but they are entire topics in their own right, not to be taken lightly.

Like learning to speak any human language, there is much more to learn than the basic grammar and syntax of the language. You won't go straight from speaking English to writing a great novel. Similarly, you won't go from writing C++ to creating an operating system. But what is important is that you now have the foundation to learn the concepts and ideas that are necessary to take the next step. Here are a few suggestions for what you should next:⁸⁵

- 1) Start to read books about software engineering and algorithm design. Books like Programming Pearls by Jon Bentley will give you an entertaining introduction to some of the non-language aspects of programming including basic algorithm analysis, design and estimation.
- 2) Write programs. Start by imitating other existing software—write clones of existing tools, learning the libraries that you need to do it. Then get involved—find an internship or work on an open source project. The more code you write, the more bad code you will write, but it is only by writing bad code that you will eventually learn to write good code.
- 3) Read about other disciplines—not just programming. Learn about software testing; learn about project management; learn about product management; learn about marketing. In the end, the more you understand about the entire software development process, the closer you will come to being a well-rounded developer, architect or executive.
- 4) Find other programmers—work with them, learn from them. This is one of the benefits of taking a course at a university or an internship.
- 5) Find a mentor who has walked your path. Words on a page can't answer the questions an author didn't think of; having someone like you can help you leap over many roadblocks. Be respectful, but don't be afraid to ask questions and show that you don't know something. A state of confusion is a great learning opportunity!
- 6) Enjoy programming. If you aren't having fun, then you probably don't want to do it full time as a career. Keep it fun. Don't do boring things that make you not want to program.

You've now reached the end of this book, but the beginning of your career. Good luck!

⁸⁵ Several of my suggestions were inspired by the outstanding essay Teach Yourself Programming in Ten Years, by Peter Norvig: http://norvig.com/21-days.html

## Chapter 2 quiz solution

- 1. What is the correct value to return to the operating system upon the successful completion of a program?
  - A. -1
  - B. 1
  - C. 0
  - D. Programs do not return a value.

- 2. What is the only function all C++ programs must contain?
  - A. start()
  - B. system()
  - C. main()
  - D. program()

- 3. What punctuation is used to signal the beginning and end of code blocks?
  - A. { }
  - B. -> and <-
  - C. BEGIN and END
  - D. ( and )

- 4. What punctuation ends most lines of C++ code?
  - A. .
  - B. ;
  - C. :
  - D. '

- 5. Which of the following is a correct comment?
  - A. */ Comments */
  - B. ** Comment **
  - C. /* Comment */
  - D. { Comment }

- 6. What header file do you need to use to get access to cout?
  - A. stream
  - B. nothing, it is available by default
  - C. iostream
  - D. using namespace std;

## Chapter 3 quiz solution

- 1. What variable type should you use if you want to store a number like 3.1415?
  - A. int
  - B. char
  - C. **double**
  - D. string

- 2. Which of the following is the correct operator to compare two variables?
  - A. :=
  - B. =
  - C. equal
  - D. **==**

- 3. How do you get access to the string data type?
  - A. It is built into the language, so you don't need to do anything
  - B. Since strings are used for IO, you include the iostream header file
  - C. **You include the string header file**
  - D. C++ doesn't support strings

- 4. Which of the following is not a correct variable type?
  - A. double
  - B. **real**
  - C. int
  - D. char

- 5. How can you read in an entire line from the user?
  - A. use cin>>
  - B. Use readline
  - C. **use getline**
  - D. You cannot do this easily

- 6. What would be displayed on the screen for this expression in C++: cout << 1234/2000?
  - A. 0
  - B. .617
  - C. Roughly .617, but the result cannot be precisely stored in a floating point number
  - D. It depends on the types of the two sides of the equation

- 7. Why does C++ need a char type if there are already integers?
  - A. Because characters and integers are completely different kinds of data, one is a number, one is a letter
  - B. For backward compatibility with C
  - C. **To make it easy to read in, and print out, actual characters rather than numbers, even though chars are stored as numbers**
  - D. For internationalization support, to handle languages like Chinese and Japanese, that have many characters

## Chapter 4 quiz solution

- 1. Which of the following is true?
  - A. 1
  - B. 66
  - C. .1
  - D. -1
  - E. All of the above

- 2. Which of the following is the Boolean operator for Boolean and?
  - A. &
  - B. &&
  - C. |
  - D. |&

- 3. What does the expression ! ( true && ! ( false || true ) ) evaluate to?
  - A. true
  - B. false

- 4. Which of the following shows the correct syntax for an if statement?
  - A. if expression
  - B. if { expression
  - C. if ( expression )
  - D. expression if

## Chapter 5 quiz solution

- 1. What is the final value of x when the code int x; for(x=0; x<10; x++) {} is run?
  - A. 10
  - B. 9
  - C. 0
  - D. 1

(If this confuses you, consider what happens if you add a cout statement after the end of the for loop.)

- 2. When does the code block following while(x<100) execute?
  - A. **When x is less than one hundred**
  - B. When x is greater than one hundred
  - C. When x is equal to one hundred
  - D. While it wishes

- 3. Which is not a loop structure?
  - A. for
  - B. do-while
  - C. while
  - D. **repeat until**

- 4. How many times is a do-while loop guaranteed to loop?
  - A. 0
  - B. Infinitely
  - C. **1**
  - D. Variable

## Chapter 6 quiz solution

- 1. Which is not a proper prototype?
  - A. int func(char x, char y);
  - B. double func(char x)
  - C. void func();
  - D. char x();

(Note the missing semicolon.)

- 2. What is the return type of the function with prototype: int func(char x, double v, float t);
  - A. char
  - B. int
  - C. float
  - D. double

- 3. Which of the following is a valid function call (assuming the function exists)?
  - A. func;
  - B. func x, y;
  - C. func();
  - D. int func();

- 4. Which of the following is a complete function?
  - A. int func();
  - B. int func(int x) {return x=x+1;}
  - C. void func(int) {cout<<"Hello"}
  - D. void func(x) {cout<<"Hello";}

## Chapter 8 quiz solution

- 1. Which follows the case statement?
  - A. :
  - B. ;
  - C. –
  - D. A newline

- 2. What is required to avoid falling through from one case to the next?
  - A. end;
  - B. break;
  - C. Stop;
  - D. You need a semicolon

- 3. What keyword covers unhandled possibilities?
  - A. all
  - B. contingency
  - C. default
  - D. other

- 4. What is the result of the following code?

```
int x = 0;
switch ( x )
{
    case 1: cout << "One";
    case 0: cout << "Zero";
    case 2: cout << "Hello World";
}
```

  - A. One
  - B. Zero
  - C. Hello World
  - D. ZeroHello World
