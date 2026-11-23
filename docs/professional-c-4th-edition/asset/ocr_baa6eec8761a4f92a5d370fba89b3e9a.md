# Things to Remember

+   > Traditional life-cycle models
+   > The tradeoffs of different models
+   > The main principles behind Extreme Programming
+   > Scrum as an example of an Agile process
+   > Other processes you have used in the past
+   > Principles behind Source Code Control solutions

# Types of Questions

The most common question you'll be asked is to describe the process that your previous employer used. Be careful, though, not to disclose any confidential information. When answering, you should mention what worked well and what failed, but try not to denounce any particular methodology. The methodology you criticize could be the one that your interviewer uses.

Almost every candidate is listing Scrum/Agile as a skill these days. If the interviewer asks you about Scrum, he probably doesn't want you to simply recite the textbook definition—the interviewer knows that you can read the table of contents of a Scrum book. Instead, pick a few ideas from Scrum that you find appealing. Explain each one to the interviewer along with your thoughts on it. Try to engage the interviewer in a conversation, proceeding in a direction in which he is interested based on the cues that he gives.

If you get a question regarding Source Code Control, it will most likely be a high-level question. You should explain the general principles behind Source Code Control solutions, mention the fact that there are commercial and free open-source solutions available, and possibly explain how Source Code Control was implemented by your previous employer.

# CHAPTER 25: WRITING EFFICIENT C++

Efficiency questions are quite common in interviews because many organizations are facing scalability issues with their code and need programmers who are savvy about performance.

# Things to Remember

+   > Language-level efficiency is important, but it can only go so far; design-level choices are ultimately much more significant.
+   > Algorithms with bad complexity, such as quadratic algorithms, should be avoided.
+   > Reference parameters are more efficient because they avoid copying.
+   > Object pools can help avoid the overhead of creating and destroying objects.
+   > Profiling is vital to determine which operations are really consuming the most time, so you don't waste effort trying to optimize code that is not a performance bottleneck.