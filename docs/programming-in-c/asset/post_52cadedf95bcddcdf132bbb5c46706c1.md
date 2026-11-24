
if (n<0) exit(). Or, we could do this by the statement if (n<0) return 0, as has been done here.

This will ensure that if a negative number is entered, we get the factorial as 0 and the program terminates gracefully.

We should also note that recursive programs simulate the use of stack. Memory organization will be discussed in detail in Chapter 18. We write to the stack and retrieve information from the stack. Talking to stack is called push and retrieving or reading or getting value from the stack is known as pop. The feature of stack is last in first out, and therefore we get the value of the data entered last first, as illustrated in the example below.

We push or pop only through the top of the stack. Let us assume that we want to push a, b and c, one at a time. We push 'a'. It will be on top of stack. When we push b, a will be pushed to the next lower location and b will occupy the top of the stack. Next, when we push 'c', 'c' will occupy the top of the stack, 'b' one location before and 'a' one location before 'b'. Thus we can push data till the stack becomes full. If we pop the stack now it will eject 'c', then 'b' and so on. Thus we pop on a last in first out basis.

Reconsider the factorial program in which we were storing intermediate results in a stack like manner and popping LIFO. Take the example of finding the factorial of 4. On the first call we get 4 * fact(3). We push this into the stack and in the next call we get 3 * fact(2). Again we push the intermediate result to stack and evaluate fact(2) to get 2 * fact(1). This is also put to stack. Now we pass fact (1) and get fact(1) as 1, after which we get the value of fact(2) by popping fact(2) as 2 * fact(1). The popping continues till the result is obtained. Such a conceptualization will help you to understand recursion easily.

We had discussed in Chapter 10 a problem to reverse the characters in a string. The same program can be executed recursively. As we know, \0 is appended at the end of the string. This property can also be used to solve the problem.

The program for reversing a word is given in Example 13.2.

```c
/*Example 13.2
to reverse a string using recursion*/
#include<stdio.h>
#include<conio.h>
#include<string.h>
int main()
{
    char *wp="abcdefgh";
    void rev(char *w);
    rev(wp);
}
void rev(char *w1)
{
    char w=*w1;
    if (w!='\0') rev(++w1);
    putch(w);
}
```

```
Result of program
hgfedcba
```

### How does the program work?

The string wp is passed to the function rev. The first character is assigned to char w in the function. The leading character a from the string wp will be the first character of ‘w’. Since w is not NULL(‘\0’) the function rev is called after incrementing the pointer. The pointer points to the next character in the string, which is b. Now a is pushed to stack. Now the string *w1 starts from the character b because of the increment. The function rev is called with w1 which begins with b now. It is copied to w and again the if statement is entered. Again since b is not NULL, function rev is called, and on pushing b to stack. We get NULL in the next increment after pushing h, i.e., (++w1). Therefore the next statement putch is executed which pops a character at a time in the reverse order of pushing. Thus the word has been reversed. Note that w1 is the address which points to the first character. It is obvious recursion which is neither easy to explain nor easily understood as the problem below will confirm.

## THE TOWER OF HANOI PROBLEM

There is a story similar to the Tower of Hanoi problem as given below:

In the great temple of Brahma in Benares, on a brass plate under the dome that marks the centre of the world, there are 64 disks of pure gold that the priests carry one at a time between these diamond needles according to Brahma’s immutable law: No disk may be placed on a smaller disk.

In the beginning of the world all 64 disks formed the Tower of Brahma on one needle. Now, however, the process of transfer of the tower from one needle to another is in the mid course. When the last disk is finally in place, once again forming the Tower of Brahma but on a different needle, then will come the end of the world and all will turn to dust. There are supposed to be 64 gold discs. If each move of the disc takes a second, it will take 600,000,000,000 years to transfer the 64 discs from source to destination following the rule.

The problem is given as below. There are three poles called source, destination and temp. Source is stacked with a number of disks of different sizes. Each disk has a hole in the centre. Source is stacked with the largest disk at the bottom and the smallest disk on the top as shown in Figure 13.1.

![](img/87f4be1ee3faa964aa0d76e3921b5da8_279_0.png)

Figure 13.1 Tower of Hanoi

The game is to transfer the disks from source to destination by observing the following rules.

- (a) Only one disk can be moved at a time
- (b) We cannot place a larger disk on top of a smaller disk.
- (c) The disk removed can be put only on one of the three poles immediately; not even temporarily on an additional pole or ground.

GIVEN: three poles

a set of discs on the first pole, discs of different sizes, the smallest discs at the top

GOAL: move all the discs from the left pole to the right one.

CONDITIONS: only one disc may be moved at a time.

A disc can be placed either on an empty pole or on top of a larger disc.

Let us try to understand the complexity of the exercise by taking simple examples. Assume there are two disks called 1 and 2 on the source. Disc 1 is on top.

![](img/87f4be1ee3faa964aa0d76e3921b5da8_280_0.png)

The following steps are involved in the transfer of disks from source to destination following the rules:

- 1. Transfer 1 from S (Source) to T (Temp)
- 2. Transfer 2 from S to D (Destination)
- 3. Transfer 1 from T to D

Thus, in three steps we could transfer the disks from source to destination by observing all the rules.

![](img/87f4be1ee3faa964aa0d76e3921b5da8_280_1.png)

Let us now take three disks in source:

The steps involved in transferring the three discs from source to destination by observing the rules are given below:

- 1. Transfer 1 to D
- 2. Transfer 2 to T
- 3. Transfer 1 from D to T
- 4. Transfer 3 from S to D
- 5. Transfer 1 from T to S
- 6. Transfer 2 from T to D
- 7. Transfer 1 from T to D

This is a 7-step process. Since the transfer of 2 disks took (2² - 1), i.e., 3 steps, the transfer of 3 disks will take (2³ - 1), i.e., 7 steps. Can we expect that transfer of 4 disks will take 15 steps? Yes, let us assume disc 4 as the largest and disc 1 as the smallest.

![](img/87f4be1ee3faa964aa0d76e3921b5da8_280_2.png)

- Step 1: Transfer 1 from S to T
- Step 2: Transfer 2 from S to D
- Step 3: Transfer 1 from T to D
- Step 4: Transfer 3 from S to T
- Step 5: Transfer 1 from D to S
- Step 6: Transfer 2 from D to T
- Step 7: Transfer 1 from S to T
- Step 8: Transfer 4 from S to D
- Step 9: Transfer 1 from T to D
- Step 10: Transfer 2 from T to S
- Step 11: Transfer 1 from D to S
- Step 12: Transfer 3 from T to D
- Step 13: Transfer 1 from S to T
- Step 14: Transfer 2 from S to D
- Step 15: Transfer 1 from T to D

Now observe what we have done and how we have achieved the transfer of disks from source to destination without violating the rules.

We have also followed a set pattern. Observe that when there were two disks we transferred the largest disk at step 2 when there were totally three steps.

When there were three disks, we took seven steps and exactly at the 4th step we transferred the largest disk. Similarly, when there were 4 disks, we had finally transferred the largest disk at the 8th step. The balance steps were 7 and exactly at the next 4th step, i.e., at the 12th step we transferred the second largest to D. Similarly, three more steps we had taken to transfer the next two disks and at the second step (after 12th) we had transferred the third largest. Thus we could see that there is a set pattern in transferring the disks.

Therefore, if there are n disks, divide the problem into two:

- Part 1 - Transfer (n - 1) disks from source to temp.
- Part 2 - Transfer the nth disk to destination.

We see from the examples that when the nth disk is transferred, the (n - 1) disks are at temp in all cases seen. Now the task is to transfer the (n - 1) disks from temp to destination using source as temp.

The second step can now be solved recursively using the same algorithm.

We will now write the program. Since we cannot physically transfer disks in a computer, we will have to simulate. We number the disks from 1 to n, and call the largest disk which is at the bottom as the nth disk, the next above as (n - 1) and the top most as 1 as shown in the figure below:

![](img/87f4be1ee3faa964aa0d76e3921b5da8_281_0.png)
