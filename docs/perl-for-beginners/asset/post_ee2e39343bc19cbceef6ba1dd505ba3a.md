
## Perl for Beginners

Geoffrey Sampson

![](img/0d3308acf1c83d04db71fdd2267f3c0f_0_0.png)

1st edition

© 2014 Geoffrey Sampson & bookboon.com

ISBN 978-87-7681-623-0

## Contents

- Note 8
- 1 Introduction 9
- 2 Getting started 12
- 3 Data types 17
- 4 Operators 19
  - 4.1 Number and string operators 19
  - 4.2 Combining operator and assignment 21
  - 4.3 Truth-value operators 23
- 5 Flow of control: branches 26
- 6 Program layout 27
- 7 Built-in functions 30
- 8 Flow of control: loops 34
- 9 Reading from a file 37
- 10 Pattern matching 44
  - 10.1 Matching and substitution 44
  - 10.2 Character classes 45
  - 10.3 Complement classes and indefinite repetition 48
  - 10.4 Capturing subpatterns 50
  - 10.5 Alternatives 52
  - 10.6 Escaping special characters 52
  - 10.7 Greed versus anorexia 53
  - 10.8 Pattern-internal back-reference 54
  - 10.9 Transliteration 56
- 11 Writing to a file 57
  - 11.1 Reading, writing, appending 57
  - 11.2 Pattern-matching modifier letters 61
  - 11.3 Generalizing special cases 63
- 12 Arrays 65
  - 12.1 Tables with numbered cells 65
  - 12.2 An example 66
  - 12.3 Assigning a list to an array 69
  - 12.4 Adding elements to and removing them from arrays 70
  - 12.5 Other operations on arrays 71
- 13 Lists 74
- 14 Scalar versus list context 77
- 15 Two-dimensional tables 81
- 16 User-defined functions 85
  - 16.1 Adapting Perl to our own tasks 85
  - 16.2 The structure of a user-defined function 86
  - 16.3 A second example 89
  - 16.4 Multi-argument functions 91
  - 16.5 Divide and conquer 92
  - 16.6 Returning a list of values 92
  - 16.7 "Subroutines" and "functions" 96
- 17 Hash tables 98
  - 17.1 Tables indexed by strings 98
  - 17.2 Creating a hash 100
  - 17.3 Working through a hash table 102
  - 17.4 Advantages of hash tables 104
  - 17.5 Hashes versus references to hashes 107
- 18 Formatted printing 109
- 19 Built-in variables 115
- 20 The debugger 121
- 21 Beyond the introduction 126
- Endnotes 129

![](img/0d3308acf1c83d04db71fdd2267f3c0f_3_0.png)

![](img/0d3308acf1c83d04db71fdd2267f3c0f_4_0.png)

![](img/0d3308acf1c83d04db71fdd2267f3c0f_5_0.png)

![](img/0d3308acf1c83d04db71fdd2267f3c0f_5_1.png)

SIMPLY CLEVER

## We will turn your CV into an opportunity of a lifetime

Do you like cars? Would you like to be a part of a successful brand? We will appreciate and reward both your enthusiasm and talent. Send us your CV. You will be surprised where it can take you.

Send us your CV on www.employerforlife.com

Click on the ad to read more

![](img/0d3308acf1c83d04db71fdd2267f3c0f_6_0.png)

## DENMARK IS HIRING

Are you looking to further your cleantech career in an innovative environment with excellent work/life balance? Think Denmark! Visit cleantech.talentattractiondenmark.com

> "In Denmark you can find great engineering jobs and develop yourself professionally. Especially in the wind sector you can learn from the best people in the industry and advance your career in a stable job market."
> Mireia Marré,
> Advanced Engineer from Spain.
> Working in the wind industry in Denmark since 2010.

Empower your career - think Denmark

## Note

All code examples in this textbook have been tested, but it is always possible that bugs may have crept in. Any reader finding an error is warmly invited to let me know, via the e-mail address listed on my website www.grsampson.net – when a revised edition corrects the mistake, you will be acknowledged (if wished) by name.

Geoffrey Sampson
July 2014

## 1 Introduction

Since its creation in 1987 Perl has become one of the most widely used programming languages. One measure of this is the frequency with which various languages are mentioned in job adverts. The site www.indeed.com monitors trends: in 2010 it shows that the only languages receiving more mentions on job sites are C and its offshoots C++ and C#, Java, and JavaScript.

Perl is a general-purpose programming language, but it has outstanding strengths in processing text files: often one can easily achieve in a line or two of Perl code some text-processing task that might take half a page of C or Java. In consequence, Perl is heavily used for computer-centre system admin, and for Web development – Web pages are HTML text files.

Another factor in the popularity of Perl is simply that many programmers find it fun to work with. Compared with Perl, other leading languages can feel worthy but tedious.

Perl is a language in which it is easy to get started, but – because it offers handy ways to do very many different things – it takes a long time before anyone finishes learning Perl (if they do ever finish). One standard reference, Steven Holzner’s Perl Black Book (second edn, Paraglyph Press, 2001) is about 1300 dense pages long. So, for the beginner, it is important to focus on the core of the language, and avoid being distracted by all the other features which are there, but are not essential in the early stages.

This book helps the reader to do that. It covers everything he or she needs to know in order to write successful Perl programs and grow in confidence with the language, while shielding him or her from confusing inessentials.1 Later chapters contain pointers towards various topics which have deliberately been omitted here. When the core of the language has been thoroughly mastered, that will be soon enough to begin broadening one’s knowledge. Many productive Perl programmers have gaps in their awareness of the full range of language features.

The book is intended for beginners: readers who are new to Perl, and probably new to computer programming. The book takes care to spell out concepts that would be very familiar to anyone who already has experience of programming in some other language. However, there will be readers who use this book to begin learning Perl, but who have worked with another language in the past. For the benefit of that group, I include occasional brief passages drawing attention to features of Perl that could be confusing to someone with a background in another language. Programming neophytes can skim over those passages.

The reader I had in mind as I was writing this book was a reader much like myself. Someone who is not particularly interested in the fine points of programming languages for their own sake, but who wants to use a programming language because he has work he wants to get done, and programming is a necessary step towards doing it. As it happens, I am a linguist by training, and much of my own working life is spent studying patterns in the way the English language is used in everyday talk. For this I need to write software to analyse files of transcribed tape-recordings, and Perl is a very suitable language to use for this. Often I am well aware that the program I have written is not the most elegant possible solution to some task at hand, but so long as it works correctly I really don’t care. If some geeky type offered to show me how I could eliminate several lines of code, or make my program run twice as fast, by exploiting some little-known feature of the language which would yield a program delivering exactly the same results, I would not be very interested.

Too many computing books are written by geeks who lose sight of the fact that, for the rest of us, computers are tools to get work done rather than ends in themselves. Making programs short is good if it makes them easier to grasp and hence easier to get right; but if brevity is achieved at the cost of obscurity, it is bad. As for speed: computer programs run so fast that, for most of us, speeding them up further would be pointless. (For every second of time my programs take to run, I probably spend a day thinking about the results they produce.)

That does not mean that, in writing this book, I would have been justified in focusing only on those particular elements of Perl which happen to be useful in my own work and ignoring the rest – certainly not. Readers will have their own tasks for which they want to write software, which will often be very different from my tasks and will sometimes make heavy use of aspects of Perl that I rarely exploit. I aim to cover those aspects, as well as the ones which I use frequently. But it does mean that the book aim is oriented towards Perl programming as a practical tool – rather than as a labyrinth of fascinating intellectual arcana.

If, after working through this book, you decide to make serious use of Perl, sooner or later you will need to consult some larger-scale Perl book – one organized more as a reference manual than a teaching introduction. This short book cannot pretend to cover the reference function, but there is a wide choice of books which do. (And of course there are plenty of online reference sources.) Many Perl users will not need to go all the way to Steven Holzner’s 1300-pager quoted above. The manual which I use constantly is a shorter one by the same author, Perl Core Language Little Black Book (second edn, Paraglyph Press, 2004) – I find Holzner’s approach particularly well suited to my own style of learning, but readers whose learning styles differ might find that other titles suit them better.
