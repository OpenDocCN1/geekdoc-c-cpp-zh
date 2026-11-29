![](bbox=[0.246, 0.063, 0.896, 0.132])

Figure 6-1: The employees at the five stations can communicate only with their immediate neighbors.

Let's suppose that there are 7 parrots by Art at the main terminal, 5 parrots by Belinda, 3 parrots by Cory, 10 parrots by Debbie, and 2 parrots by Evan at the last station. The total number of parrots is thus 27. The question is, how are the employees going to work together to communicate this total to Art? Any solution to this problem is going to require a chain of communications all the way from the main terminal to the end of the line and back. The staff member at each platform will be requested to count parrots and will then report his or her observations. Even so, there are two distinct approaches to this communications chain, and those approaches correspond to the head recursion and tail recursion techniques in programming.

# Approach 1

In this approach, we keep a running total of the parrots as we progress through the outbound communications. Each employee, when making the request of the next employee down the line, passes along the number of parrots seen so far. When we get to the end of the line, Evan will be the first to discover the parrot total, which he will pass up to Debbie, who will pass it to Cory, and so on (as shown in Figure 6-2).

![](bbox=[0.246, 0.545, 0.896, 0.65])

Figure 6-2: Numbering of steps taken in Approach 1 for the parrot-counting problem

+   1. ART begins by counting the parrots around his platform. He counts 7 parrots.
+   2. ART to BELINDA: "There are 7 parrots here at the main terminal."
+   3. BELINDA counts 5 parrots around her platform for a running total of 12.
+   4. BELINDA to CORY: "There are 12 parrots around the first two stations."
+   5. CORY counts 3 parrots.