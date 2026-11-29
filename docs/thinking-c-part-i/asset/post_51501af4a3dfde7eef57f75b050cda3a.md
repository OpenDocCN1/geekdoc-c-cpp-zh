
## Thinking C++ Part I

![](img/e9fd533c0546735e7c902de7b7a8f521_0_0.png)

Dr. Randy M. Kaplan

![](img/e9fd533c0546735e7c902de7b7a8f521_1_0.png)

Digitized by the Internet Archive in 2023

## Thinking C++ Part I

Dr. Randy Kaplan

A Publication of the Programming Institute May 2017

## Table of Contents

- Table of Contents ........................ 2
- Forward .................................... 4
- Chapter 1 .................................. 8
- Introduction ............................... 8
- A Lost Art ................................. 8
- Lately Discovered .......................... 8
- Chapter 2 .................................. 11
- Learning a Programming Language is like Learning Any Other Language ... 11
- Chapter 3 .................................. 13
- Vocabulary of C++ .......................... 13
- Punctuation in C++ ......................... 14
- On to the Vocabulary of C++ ................ 18
- Beginning Vocabulary in the C++ Programming Language ... 20
- Chapter 4 .................................. 23
- C++ Expressions ............................ 23
- 6 Key Parts of an Expression ............... 23
- Chapter 5 .................................. 32
- Our First Sentences in the C++ Language .... 32
- Strings .................................... 41
- The Output Sentence ........................ 43
- The Input Sentence ......................... 46
- Chapter 6 .................................. 54
- Conditional Statements ..................... 54
- Chapter 7 .................................. 75
- Iteration .................................. 75
- Chapter 8 .................................. 107
- One Variable/Many Memory Locations ......... 107
- Introduction to Arrays ..................... 108
- Section 8.1 Conditional Done Industrial Style ... 126
- Chapter 9 .................................. 135
- The Function of Functions .................. 135
- Chapter 10 ................................. 144
- Summary – Thinking C++ ..................... 144
- Appendix A ................................. 146
- Punctuation and Vocabulary ................. 146
- Appendix B ................................. 150
- Sentences and Paragraphs ................... 150
- Final Examination.................................................................... 151

## Forward

Another book about C++ programming? Do we really need another book about C++ programming? Aren’t there enough books about C++ programming? Well as a long time programmer, I personally think there can never be enough books about C++ programming. In fact, I believe our poor performance in teaching novices how to program supports this notion. We have lots of books but how is it that we fail so miserably when we try to teach programming?

One problem is that the institutions that teach programming have not changed their basic teaching approach in years. They certainly have not paid much attention to the data about teaching programming and in not paying attention they have missed some of the problems induced by the way we teach people to program. So, yes, one more book about programming.

Another important aspect of the way that we program is that most of the people teaching others to program have not done a substantial amount of programming themselves. This means they are teaching with a deficit before they even begin to teach programming. It cannot be assumed that a person teaching you to program actually KNOWS how to program and has done any substantial amount of programming. The author, for example, has over 40 years of programming experience. Few teachers, teaching programming in the university have anywhere near that much experience.

Most of us “old heads” who learned to program in the day when computers were not so ubiquitous had to take a different approach to programming a computer. We had to somehow become the computer. We had to imagine that we were following the instruction in a computer program and that we could see what was happening in the program. That may sound as if it would be impossible; to imagine what a program does as it is running in this seemingly ultra-complex machine. The truth is that the complexity of the machine has nothing to do with learning to program. Because we are human beings and because WE invented programming languages so we could write programs we should be able to follow the instructions in a program in order to understand what the computer is doing. Unfortunately, this particular bit is missing from most classes in programming and students have to suffer along in painful silence while they are writing, re-writing, and re-re-writing programs until they run. After a fashion they may learn what the program is actually doing but typically by the end of a CS1 type course they have little understanding of what they are doing, and CS2 turns into a disaster for them.

- If the reader will be teaching programming it is suggested that they take a look at and obtain a copy of “Teaching Programming,” a new book by this author scheduled to be released in 2017.
- Although we might want to revisit some of their experience through their braggadocio.

The approach I espouse in this book is quite different from other books but it is not a new approach as far as programming goes. After watching students struggle with their programs again and again and after thinking about what is missing from their education it dawned on me that what was missing was the very thing that we all have to do when we learned something new. We had to understand what was happening in order to understand how to do it. That makes a lot of sense doesn't it? We had to understand it first before we did it. A simple example of this in practice is the table saw.

Let a person approach a table saw and ask them to cut a piece of wood in a certain way without any prior instruction and you are taking a huge risk. Chances are without that instruction they will lose a finger or two in the process. Now I know there are some teachers that believe that losing a finger or two WILL result in a lesson, but there are less painful ways to learn and one would definitely question the methods of these teachers who espouse the table saw approach to programming.

I would never touch a computer unless I knew what it was doing. In fact my first experiences with a computer were so horrendous that I often thought I could never be a programmer. It was just impossible to write instructions that the damn thing would understand. Over the years though I learned to understand computers in terms of how they understood my instructions and this made all the difference.

The premise of this book is that you don't have to have a computer in order to learn to program one. In case you are interested you cannot learn to be a programmer in an hour or in a day. That just isn't possible. Those students brought up on such notions are in for a big surprise when they arrive to their first programming classes. The approach today is just part of that notion that we must give students immediate gratification and it doesn't matter that they understand what they are doing. Of course we in higher education receive these students and we must re-introduce the reality of programming to them.

So for all of you who have picked up this book and do plan to read it, there are two requests that I ask you to agree to before reading this book. First, that you pay attention to the details. There is an old saying that the “devil is in the details,” and in programming that saying was never so true. You must attend to the details in order to become a programmer. There is no getting away from this. Second is that as you are reading this book, at no time will you employ a computer to do anything in this book. You will use your mind to do all of the work. After all it is still the case that the mind in the most powerful computer in existence today. It can handle deciphering code and follow the instructions. It may not be as fast as a computer, but it is certainly as competent as any computer. If you agree to these two things, then proceed. And if not, please, return this book, and purchase one of the 100’s of other “How to program in C++” books. You will be doing yourself a favor and also making less bother for me.

### But will I be able to learn to program a computer?

(You may completely ignore the following section of this book as it may be somewhat discouraging.)

There is a trend today that would indicate that ANYONE can learn to program a computer. The trend is indicated by such things as the “learn-to-program-in-a-day” efforts that have been going on for the past couple of years. To me, it is unfortunate that these efforts have been going on because in the end they are not proven. There is no data that proves the success of these programs. In my days as a software engineer, I have learned the following about wanting to learn to program. They can roughly be divided in several classes which include:

- - The Naturals (best or highest level)
- - The Naturals –
- - The Workers
- - The Workers –
- - The Shouldn’t Be’s (lowest level)

For the most part these categories are self explanatory. They do not say anything about whether a Worker could in fact move up a level to a Worker or down a level to a Shouldn’t Be. The only purpose these serve is to delineate the “pre-skill” levels of people who are learning to program. With this information it may give you some insight into whether or not your student or student would turn out to be a viable or invisible programmer. For those of you using this book as a vehicle for teaching programming, you can use the above categories to gain some idea of the challenge you face. For those of you using this book as a vehicle for learning C++ you will be able to understand something about your frustration level as you proceed.
