# Program 14-2 (continued)

```
7
8 int main()
9 {
10 message(3);
11 return 0;
12 }
13
14 //***************************************************************
15 // Definition of function message. If the value in times *
16 // is greater than 0, the message is displayed and the *
17 // function is recursively called with the argument *
18 // times - 1. *
19 //***************************************************************
20 void message(int times)
21 {
22 cout << "Message " << times << ".\n";
23 if (times > 0)
24 {
25 message(times - 1);
26 }
27 cout << "Message " << times << " is returning.\n";
28 }
```

# Program Output

Message 3.
Message 2.
Message 1.
Message 0.
Message 0 is returning.
Message 1 is returning.
Message 2 is returning.
Message 3 is returning.

You should consider the use of recursion when there is a way to express the solution of a problem in terms of solutions of simpler, or smaller, problems of the same type. As an example, one can envision sorting a long list of names by splitting the list into two sublists and assigning the two sublists to two different people to sort. Once the sublists are sorted, they can be merged into a sorted version of the original list by a suitable collating process. In this case, the problems of sorting the sublists are the simpler problems of the same type, and the base cases occur when the sublists consist of a single name.

Let's look at a simple example of recursion that performs a useful task. The function frequency counts the number of times a specific character appears in a string.

```
int frequency(char ch, string inputString, int position)
{
if (position == inputString.length()) //base case
return 0;
if (inputString[position] == ch)
```