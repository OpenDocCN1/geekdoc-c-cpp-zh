
(which is a member function) the failing student records from the original vector. Write the program this way.

- b. Consider the efficiency of this solution. You are potentially erasing O(N) members from the middle of a vector. You have to move a lot of members in this case. erase from the middle of a vector is an O(N) operation. Give a big-O estimate of the running time for this program.

- c. If you used a list<StudentInfo>, what are the run-times for the erase and insert functions? Consider how the time efficiency of erase for a list affects the run-time for the program. Rewrite this program using a list instead of a vector. Remember that a list provides neither indexing nor random access and its iterators are only bidirectional, not random access.

- 5. Physics and Mathematics is one of the popular subject combinations in a school. With a list of student names for each subject, use a generic set_intersection function to create a list of students who take the subject combination.

Here is an example of set_intersection to intersect set A with B and store the result in C, where all sets are sets of strings:

```
#include <iterator>
#include <set>
#include <string>
...
set<string> C;
// Note space between >> in line below
insert_iterator<set<string> > ciIterator(C, C.begin());
set_intersection(A.begin(), A.end(),
                 B.begin(), B.end(),
                 ciIterator);
// set C now contains the intersection of A and B
```

- 6. In this project you are to create a database of books that are stored using a vector. Keep track of the author, title, and publication date of each book. Your program should have a main menu that allows the user to select from the following: (1) Add a book's author, title, and date; (2) Print an alphabetical list of the books sorted by author; and (3) Quit.

You must use a class to hold the data for each book. This class must hold three string fields: one to hold the author's name, one for the publication date, and another to hold the book's title. Store the entire database of books in a vector in which each vector element is a book class object.

To sort the data, use the generic sort function from the <algorithm> library. Note that this requires you to define the < operator to compare two objects of type Book so that the author field from the two books are compared.

![](img/c90b04008604404dac5baf37159858ca_1041_0.png)

A sample of the input/output behavior might look as follows. Your I/O need not look identical, this is just to give you an idea of the functionality.

```
Select from the following choices:
1.      Add new book
2.      Print listing sorted by author
3.      Quit
1
Enter title:
More Than Human
Enter author:
Sturgeon, Theodore
Enter date:
1953
```

```
Select from the following choices:
1.      Add new book
2.      Print listing sorted by author
3.      Quit
1
Enter title:
Problem Solving with C++
Enter author:
Savitch, Walter
Enter date:
2015
```

```
Select from the following choices:
1.      Add new book
2.      Print listing sorted by author
3.      Quit
2
The books entered so far, sorted alphabetically by author are:
Savitch, Walter.      Problem Solving with C++.    2015.
Sturgeon, Theodore.   More Than Human.            1953.
```

```
Select from the following choices:
1.      Add new book
2.      Print listing sorted by author
3.      Quit
1
Enter title:
At Home in the Universe
Enter author:
Kauffman
Enter date:
1996
```

```
Select from the following choices:
1. Add new book
2. Print listing sorted by author
3. Quit
2.

The books entered so far, sorted alphabetically by author are:
Kauffman, At Home in the Universe, 1996
Savitch, Walter, Problem Solving with C++, 2015.
Sturgeon, Theodore, More Than Human, 1953.
```

- 7. Redo or do for the first time Programming Project 8 from Chapter 14, except use the STL set class for all set operations and the STL linked list class to store and manipulate each individual permutation. When creating a set containing lists, make sure to place a space between the last two >'s if you are using a compiler earlier than C++11. For example, set<list<int>> defines a set where elements are linked lists containing elements of type int. The code set<list<int>> without a space will produce a compiler error. (This issue was eliminated with the release of C++11.)

- 8. You have collected a file of movie ratings where each movie is rated from 1 (bad) to 5 (excellent). The first line of the file is a number that identifies how many ratings are in the file. Each rating then consists of two lines: the name of the movie followed by the numeric rating from 1 to 5. Here is a sample rating file with four unique movies and seven ratings:

```
7
7
Harry Potter and the Order of the Phoenix
4
Harry Potter and the Order of the Phoenix
5
The Bourne Ultimatum
3
Harry Potter and the Order of the Phoenix
4
The Bourne Ultimatum
4
Wall-E
4
Glitter
1
```

Write a program that reads a file in this format, calculates the average rating for each movie, and outputs the average along with the number of reviews. Here is the desired output for the sample data:

```
Glitter: 1 review, average of 1 / 5
Harry Potter and the Order of the Phoenix: 3 reviews, average of 4.3 / 5
The Bourne Ultimatum: 2 reviews, average of 3.5 / 5
Wall-E: 1 review, average of 4 / 5
```

Use a map or multiple maps to calculate the output. Your map(s) should index from a string representing each movie's name to integers that store the number of reviews for the movie and the sum of the ratings for the movie.

- 9. Consider a text file of names, with one name per line, that has been compiled from several different sources. A sample follows:

- Jack Tressious
- Dinah Malis
- Batrine Michael
- Helene Tressious
- Bij Michael
- Sofia Malus

There are people who have the same surname and belong to the same family. We would like to create invitation cards for families, and generate a list of families to whom the invitation cards should be sent. Write a program that populates names of families from the names stored in the set template class. Read the invited names from the file, add it to the set, and then output all family names.

- 10. Do Programming Project 16 from Chapter 8 except use a Racer class to store information about each race participant. The class should store the racer's name, bib number, finishing position, and all of his or her split times as recorded by the RFID sensors. You can choose appropriate structures to store this information. Include appropriate functions to access or change the racer's information, along with a constructor.

Use a map to store the race data. The map should use the bib number as the key and the value should be the Racer object that corresponds to the bib number. With the map you won't need to search for a bib number anymore. You can directly access the splits and final position based on the bib number.

If you aren't using C++11 or higher then don't forget that you need a space between the >> characters when defining the map of vectors.

## C++ Keywords

The following keywords should not be used for anything other than their predefined purposes in the C++ language. In particular, do not use them for variable names or for programmer-defined functions. In addition to the following keywords listed, identifiers containing a double underscore (__) are reserved for use by C++ implementations and standard libraries and should not be used in your programs.

| alignas | default | if | reinterpret_cast | try |
| --- | --- | --- | --- | --- |
| alignof | delete | inline | return | typedef |
| asm | do | int | short | typeid |
| auto | double | long | signed | typename |
| bool | dynamic_cast | long | sizeof | union |
| break | else | mutable | static | unsigned |
| case | enum | namespace | static_assert | using |
| catch | explicit | new | static_cast | virtual |
| char | export | noexcept | struct | void |
| class | extern | nullptr | switch | volatile |
| const | false | operator | template | wchar_t |
| const_cast | float | private | this | while |
| constexpr | for | protected | thread_local | |
| continue | friend | public | throw | |
| decltype | goto | register | true | |

These alternative representations for operators and punctuation are reserved and should also not be used otherwise.

| and && | and_eq &= | bitor | compl ~ | not ! |
| --- | --- | --- | --- | --- |
| not_eq != | or || | or_eq |= | xor ^ | xor_eq ^= |
