
## Review

- [1] What are examples of useful STL algorithms?
- [2] What does find() do? Give at least five examples.
- [3] What does count_if() do?
- [4] What does sort(b,e) use as its sorting criterion?
- [5] How does an STL algorithm take a container as an input argument?
- [6] How does an STL algorithm take a container as an output argument?
- [7] How does an STL algorithm usually indicate “not found” or “failure”?
- [8] What is a function object?
- [9] In which ways does a function object differ from a function?
- [10] What is a predicate?
- [11] Why would you use a function or function object rather than a lambda as an argument?
- [12] What does accumulate() do?
- [13] What does inner_product() do?
- [14] Why use a copy algorithm when we could “just write a simple loop”?
- [15] What is a binary search?

## Terms

| accumulate() | find_if() | searching | algorithm |
| --- | --- | --- | --- |
| function object | sequence | application: () | generic |
| set | sort() | iota() | find() |
| inner_product() | sorting | binary_search() | upper_bound() |
| lambda | copy() | lower_bound() | predicate |
| unique_copy() | copy_if() | equal_range() | invocable |

## Exercises

- [1] Go through the chapter and do all Try this exercises that you haven't already done.
- [2] Find a reliable source of STL documentation and list every standard-library algorithm.
- [3] Implement count() yourself. Test it.
- [4] Implement count_if() yourself. Test it.
- [5] What would we have to do if we couldn't return end() to indicate “not found”? Redesign and re-implement find() and count() to take iterators to the first and last elements. Compare the results to the standard versions.
- [6] Write a binary search function for a vector<int> (without using the standard one). You can choose any interface you like. Test it. How confident are you that your binary search function is correct? Now write a binary search function for a list<string>. Test it. How much do the two binary search functions resemble each other? How much do you think they would have resembled each other if you had not known about the STL?
- [7] Define an Order class with (customer) name, address, date, and vector<Purchase> members. Purchase is a class with a (product) name, unit_price, and count members. Define a mechanism for reading and writing Orders to and from a file. Define a mechanism for printing Orders. Create a file of at least ten Orders, read it into a vector<Order>, sort it by name (of customer), and write it back out to a file. Create another file of at least ten Orders of which about a third are the same as in the first file, read it into a list<Order>, sort it by address (of customer), and write it back out to a file. Merge the two files into a third using std::merge().
- [8] Compute the total value of the orders in the two files from the previous exercise. The value of an individual Purchase is (of course) its unit price*count.
- [9] Provide a GUI interface for entering Orders into files.
- [10] Provide a GUI interface for querying a file of Orders. e.g., “Find all orders from Joe,” “Find the total value of orders in file Hardware,” and “List all orders in file Clothing.” Hint: First design a non-GUI interface; then, build the GUI on top of that.
- [11] Write a program to “clean up” a text file for use in a word query program; that is, replace punctuation with whitespace, put words into lowercase, replace don't with do not (etc.), and remove plurals (e.g., ships becomes ship). Don't be too ambitious. For example, it is hard to determine plurals in general, so just remove an s if you find both ship and ships. Use that program on a real-world text file with at least 5000 words (e.g., a research paper).
- [12] Write a program (using the output from the previous exercise) to answer questions such as: “How many occurrences of ship are there in a file?” “Which word occurs most frequently?” “Which is the longest word in the file?” “Which is the shortest?” “List all words starting with s.” “List all four-letter words.”
- [13] Provide a GUI for the program from the previous exercise.

## Postscript

The STL is the part of the ISO C++ standard library concerned with containers and algorithms. As such, it provides very general, flexible, and useful basic tools. It can save us a lot of work: reinventing the wheel can be fun, but it is rarely productive. Unless there are strong reasons not to, use the STL containers and basic algorithms. What is more, the STL is an example of generic programming, showing how concrete problems and concrete solutions can give rise to a collection of powerful and general tools. If you need to manipulate data - and most programmers do - the STL provides an example, a set of ideas, and an approach that often can help.

## Index

> Knowledge is of two kinds.
> We know a subject ourselves,
> or we know where
> we can find information on it.
> —Samuel Johnson

- Token
- != not equal 500
- & address of 439
- reference to 194, 196
- && move 494
- rvalue reference 494
- () application, operator 610
- call, operator 610
- initializer 46
- vector initializer 72
- . contents of 439
- dereference 440, 444
- iterator 553
- += scaling 40
- + addition 34
- concatenation 36
- ++ increment 39, 58
- iterator 553
- += 39
- -> auto 205
- dereference 444
- member access 444
- . member 73, 223
- member access 444
- // comment 163
- /* comment 19
- :: 144
- member 229
- namespace 209
- ; semicolon 59
- << output operator 19
- user-defined 266
- < less than 500
- less-than operator 58
- order 604
- = 494
- == and 35
- assignment 36
- assignment operator 57, 490
- delete 375
- initializer 32, 46
- Vector assignment 507
- == and = 35
- equal 34, 500, 604
- equality operator 57
- iterator 553
- = initializer 46
- =0 pure virtual 374
- >> input operator 31, 33
- string 33
- user-defined 267
- [] lambda 412
- map 578
- subscript 444, 464, 466
- {} block 484
- block 66
- format() argument 281
- initializer 36, 46
- lambda [] 412
- ~ destructor name 448

### A

- AA 2
- abstract class 361
- abstraction 54
- access 373
  - .member 444
  - -> member 444
  - control 362
- accumulate() 614
- accumulator, accumulation 201
- ad hoc polymorphism 517
- Ada 516
- addition, + 34
- address of, & 439
- adjacent_difference() 614
- age group example 397
- Alan Perlis 483
- Alexander Stepanov 151
- Alex Stepanov 435, 553
- algorithm 517
  - and container 553
  - fail 604
  - minimum 614
  - parallel 604
  - ranges 604
  - standard-library 604
  - STL 604
  - string 604
- all, rule of 496
- allocation, new 443
- allocator 523

- almost container 593
- alternatives
  - I/O error handling 261
  - to pointer 472
- analysis 117
- animation 426
- animation 32
- Anya 449
- Anya application
  - domain 356
  - operator() 610
- Application_gui_main() 421
- approximation 392
- argument 69
  - [] format() 281
  - checking function 199
  - conversion function 199
  - declaration 190
  - default 387
  - error 94
  - found 90
  - name 191
  - pointer 470
  - value template 521
- arithmetic pointer 466
- array 443
  - associative 578
  - built-in 594
- array 473, 593
- assertion 104
- assertion 36

- = Vector 507
  - and initialization 38
  - copy 490
  - move 494
  - operator, 49, 57, 490
  - self 491
- associative
  - array 578
  - container 578
- attach() 291
- attribute
  - [[fallthrough]] 64
  - [[nodiscard]] 616
- auto 361
  - return type 205
  - return variable 46
- automatic store 442
- avoiding errors 99
- Axis 297, 385, 390

### B

- b, format() 282
- bad() 588
- bad_cast 580
- base class 318, 367
- base guarantee 533
- begin() 594
- end() 500
- behavior OOP 376
- bibliography 13
- big-O 585, 621
- binary tree 580
- binary_operation, concept 520
- binary_search() 621
- bind() 580
- Bjarne Stroustrup 10, 13
- block, {} 66
- body, function 69
- Box 69
- bottom-up, top-down 128
- box, dialog 417
- Brian Kernighan 17
- browser I/O 410
- buffer 143
  - I/O 253
  - overflow 465
- builder, GUI 431
- built-in
  - array 594
  - type 222
- Button 415
- byte 439

### C

- C
- C++ and 10
- with classes 10
- C++
  - and C 10
  - and Simula 10
  - compiler 12
  - Core Guidelines 10, 12
  - design 11
  - exception 11
  - Foundation 12
  - history 10
  - ISO 8
  - stability 11
- C++11 11
- C++14 11
- C++17 11
- C++20 11
- C++98 10
- calculator example 119

- call
  - cost of virtual 370
  - implementation, function 200
  - operator () 610
  - recursive function 203
  - stack, track 203
- callee
  - error handling 91
- caller
  - error handling 90
- capacity(), Vector 506
- capture, lambda 613
- case 62
- call() 471
- callback 95
  - exception 95
  - try 530
- category iterator 597
- CC 2
- CG 12
- char 32
- character literal 32
- Checked_iterator 599
- cheat 599
  - function argument 199
  - optional 527
  - range 525
- chrono 245, 586
- Chrono 513
- cin input stream 31
- Circle 342
  - and Ellipse 345
- class 123, 226
  - abstract 361
  - base 318, 367
  - constructor 227
  - derived 367, 370
  - garbage collection 316
  - GUI interface 316
  - hierarchy 368
  - implementation 223
  - interface 223, 237
  - member 123, 223
  - member function 226
  - parameterized 517
  - private 142
  - public 142
  - static 186
  - template 517
- classification, I/O 252
- cleaning code 158
- clipping 339
- Clock 329
  - Polygon and 334
  - Rectangle and 302
- code
  - cleaning 158
  - file, object 21
