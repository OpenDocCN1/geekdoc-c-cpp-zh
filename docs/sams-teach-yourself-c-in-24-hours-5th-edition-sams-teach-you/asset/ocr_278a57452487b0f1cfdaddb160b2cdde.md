# LISTING 6.4 The Full Text of Badger.cpp

```
1: #include <iostream>
2:
3: using namespace std;
4: {
5:     int badger;
6:     std::cout << "How many badgers? ";
7:     std::cin >> badger;
8:
9:     do
10:     {
11:         std::cout << "Badger ";
12:         badger--;
13:     } while (badger > 0);
14:
15:     std::cout << "\n";
16:     return 0;
17: }
```

When you run the program, it asks the question “How many badgers?” and displays the word Badger that many times.

How many badgers? 5
Badger Badger Badger Badger Badger

Run this program a second time and enter 0. You will see this output:

How many badgers? 0
Badger

The user is prompted for a starting value on line 7, which is stored in the integer variable badger. In the do-while loop, the body of the loop is entered before the condition is tested, and therefore guaranteed to be executed at least once. On line 11, the word “Badger” is displayed, on line 12 the counter is decremented, and on line 13 the condition is tested. If the condition is true, execution jumps to the top of the loop on line 11; otherwise, it falls through to line 15.

The continue and break statements work in a do-while loop exactly as they do in a while loop. The only difference between a while loop and a do-while loop is when the condition is tested.

# for Loops

When programming loops, you often find yourself setting up a counter variable, testing to see whether the counter meets a condition and changing the variable’s value each time through the loop, as in this sample while loop:

```
int x = 0;
while (x < 13)
```