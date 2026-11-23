
- 3. `vector<int>::iterator p;`

  for (p = v.begin(), p++; p != v.end(); p++)
      cout << *p << " ";

- 4. D C C

- 5. B C

- 6. Either would work.

- 7. A major difference is that a vector container has random access iterators whereas a list has only bidirectional iterators.

- 8. All except slist.

- 9. vector and deque.

- 10. They all can have mutable iterators.

- 11. The stack template adapter class has no iterators.

- 12. The queue template adapter class has no iterators.

- 13. No value is returned; pop is a void function.

- 14. mymap will contain two entries. One is a mapping from 5 to "c++" and the other is a mapping from 4 to the default string, which is blank.

- 15. Yes they can be of any type, although there is only one type for each set object. The type parameter in the template class is the type of elements stored.

- 16. If 'A' is in s, then s.find('A') returns an iterator located at the element 'A'. If 'A' is not in s, then s.find('A') returns s.end().

- 17. Just note that aN + b <= (a + b)N, as long as 1 <= N.

- 18. This is mathematics, not C++, so = will mean equals not assignment.

  First note that log_N = (log_b)(log_N).

  To see this first identity, just note that if you raise a to the power log_N, you get N, and if you raise a to the power (log_b)(log_N), you also get N.

  If you set c = (log_b), you get log_N = c(log_N).

- 19. The programs should run exactly the same.

- 20. 
```
#include <iostream>
#include <vector>
#include <algorithm>

using std::cout;
using std::vector;
using std::search;
...
vector<int> target;
target.push_back(42);
target.push_back(43);
vector<int>::const_iterator result = search(v.begin(), v.end(),
                                             target.begin(), target.end());
if (result != v.end())
    cout << "Found 42, 43.\n";
else
    cout << "42, 43 not there.\n";
```

- 21. No, you must have random access iterators, and the list template class has only bidirectional iterators.

- 22. Yes, a random access iterator is also a forward iterator.

- 23. The set_union template function requires that the containers keep their elements in sorted order to allow the function template to be implemented in a more efficient way.

## PROGRAMMING PROJECTS

Visit www.myprogramminglab.com to complete many of these Programming Projects online and get instant feedback.

- 1. Write a program in which you declare a deque to store values of type double, read in ten double numbers, and store them in the deque. Then call the generic sort function to sort the numbers in the deque and display the results.

- 2. Write a program that allows the user to enter any number of student names and their scores. The program should then display the student names and scores according to the ascending order of scores. Use the template class vector and the generic sort function from the STL. Note that you will need to define a structure or class type for data consisting of one student name and score. You will also need to overload the < operator for this structure or class.

- 3. A prime number is an integer greater than 1 and divisible only by itself and 1. An integer x is divisible by an integer y if there is another integer z such that x = y * z. The Greek mathematician Eratosthenes (pronounced: Er-at-os-theneez) gave an algorithm, called the Sieve of Eratosthenes, for finding all prime numbers less than some integer N. The algorithm works like this: Begin with a list of integers 2 through N. The number 2 is the first prime. (It is instructive to consider why this is true.) The multiples of 2, that is, 4, 6, 8, etc., are not prime. We cross these off the list. Then the first number after 2 that was not crossed off is the next prime. This number is 3. The multiples of 3 are not primes. Cross the multiples of 3 off the list. Note that 6 is already gone, cross off 9, 12 is already gone, cross off 15, etc. The first number not crossed off is the next prime. The algorithm continues in this fashion until we reach N. All the numbers not crossed off the list are primes.

  - a. Write a program using this algorithm to find all primes less than a user-supplied number N. Use a vector container for the integers. Use an array of bool initially set to all true to keep track of crossed-off integers. Change the entry to false for integers that are crossed off the list.

  - b. Test for N = 10, 30, 100, and 300.

We can improve our solution in several ways:

  - c. The program does not need to go all the way to N. It can stop at N/2. Try this and test your program. N/2 works and is better but is not the smallest number we could use. Argue that to get all the primes between 1 and N the minimum limit is the square root of N.

  - d. Modify your code from part (a) to use the square root of N as an upper limit.

- 4. Suppose you have a collection of student records. The records are structures of the following type:

  ```
  struct StudentInfo
  {
      string name;
      int grade;
  };
  ```

  The records are maintained in a vector<StudentInfo>. Write a program that prompts for and fetches data and builds a vector of student records, then sorts the vector by name, calculates the maximum and minimum grades and the class average, then prints this summarizing data along with a class roll with grades. (We aren't interested in who had the maximum and minimum grade, though, just the maximum, minimum, and average statistics.) Test your program.

- 5. Continuing Programming Project 4, write a function that separates the students in the vector of StudentInfo records into two vectors, one containing records of passing students and one containing records of failing students. (Use a grade of 60 or better for passing.)

You are asked to do this in two ways, and to give some run-time estimates.

  - a. Consider continuing to use a vector. You could generate a second vector of passing students and a third vector of failing students. This keeps duplicate records for at least some of the time, so don't do it that way. You could create a vector of failing students and a test-for-failing function. Then you push_back failing student records, then erase (which is a member function) the failing student records from the original vector. Write the program this way.

  - b. Consider the efficiency of this solution. You are potentially erasing O(N) members from the middle of a vector. You have to move a lot of members in this case. erase from the middle of a vector is an O(N) operation. Give a big-O estimate of the running time for this program.

  - c. If you used a list<StudentInfo>, what are the run-times for the erase and insert functions? Consider how the time efficiency of erase for a list affects the run-time for the program. Rewrite this program using a list instead of a vector. Remember that a list provides neither indexing nor random access and its iterators are only bidirectional, not random access.

- 6. Redo (or do for the first time) Programming Project 12 from Chapter 11, except use the STL set template class instead of your own set class. Use the generic set_intersection function to compute the intersection of Q and D.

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

- 7. In this project you are to create a database of books that are stored using a vector. Keep track of the author, title, and publication date of each book. Your program should have a main menu that allows the user to select from the following: (1) Add a book's author, title, and date; (2) Print an alphabetical list of the books sorted by author; and (3) Quit.

You must use a class to hold the data for each book. This class must hold three string fields: one to hold the author's name, one for the publication date, and another to hold the book's title. Store the entire database of books in a vector in which each vector element is a book class object.

To sort the data, use the generic sort function from the <algorithm> library. Note that this requires you to define the < operator to compare two objects of type Book so that the author field from the two books are compared.

![](img/298fcbdcc3d8829b3c53e1cb0b8e9bd9_1014_0.png)
