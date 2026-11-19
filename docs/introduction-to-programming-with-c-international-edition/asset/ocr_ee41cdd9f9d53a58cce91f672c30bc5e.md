**7.13** *(Game: Rolling a die)* A die has six faces representing values 1, 2, ..., 6, respectively. Write a program that rolls a die 10000 times and displays the number of occurrences of each value.

**7.14** *(Bubble sort)* Write a sort function that uses the bubble-sort algorithm. The algorithm makes several passes through the array. On each pass, successive neighboring pairs are compared. If a pair is in decreasing order, its values are swapped; otherwise, the values remain unchanged. The technique is called a *bubble sort* or *sinking sort* because the smaller values gradually “bubble” their way to the top and the larger values sink to the bottom.

The algorithm can be described as follows:

```
```
bool changed = true;
do
{
  changed = false;
  for (int j = 0; j < listSize - 1; j++)
  if (list[j] > list[j + 1])
  {
    swap list[j] with list[j + 1];
    changed = true;
  }
} while (changed);
```
```

Clearly, the list is in increasing order when the loop terminates. It is easy to show that the *do* loop executes at most *listSize - 1* times.

Write a test program that reads in an array of ten double numbers, invokes the function, and displays the sorted numbers.

**7.15** *(Game: locker puzzle)* A school has 100 lockers and 100 students. All lockers are closed on the first day of school. As the students enter, the first student, denoted S1, opens every locker. Then the second student, S2, begins with the second locker, denoted L2, and closes every other locker. Student S3 begins with the third locker and changes every third locker (closes it if it was open, and opens it if it was closed). Student S4 begins with locker L4 and changes every fourth locker. Student S5 starts with L5 and changes every fifth locker, and so on, until student S100 changes L100.

After all the students have passed through the building and changed the lockers, which lockers are open? Write a program to find your answer and display all open locker numbers separated by exactly one space.

[Hint: Use an array of 100 bool elements, each of which indicates whether a locker is open (true) or closed (false). Initially, all lockers are closed.)

**7.16** *(Reverse bubble sort)* In Programming Exercise 7.14, you used bubble sort to reverse an array. The bubble sort function repeatedly compares the successive neighboring pairs in the array and swaps them if they are in decreasing order. Modify this program by swapping successive neighboring pairs if they are in increasing order. Write a test program that reads in an array of 15 integers, invokes the function, and displays the numbers sorted in decreasing order.

**7.17** *(Game: bean machine)* The bean machine, also known as a quincunx or the Galton box, is a device for statistical experiments named after English scientist Sir Francis Galton. It consists of an upright board with evenly spaced nails (or pegs) in a triangular form, as shown in Figure 7.10.