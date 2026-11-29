The current home for all the materials is http://homes.cs.washington.edu/~djg/teachingMaterials. Feedback, information on typos, and suggestions for improvement are most welcome.

# 7.2 INTRODUCTION

# 7.2.1 MORE THAN ONE THING AT ONCE

In sequential programming, one thing happens at a time. Sequential programming is what most people learn first and how most programs are written. Probably every program you have written in Java (or a similar language) is sequential: execution starts at the beginning of main and proceeds one assignment/call/return/arithmetic operation at a time.

Removing the one-thing-at-a-time assumption complicates writing software. The multiple threads of execution (things performing computations) will somehow need to coordinate so that they can work together to complete a task—or at least not get in each other’s way while they are doing separate things. This chapter and Chapter 8 cover basic concepts related to multithreaded programming—that is, programs where there are multiple threads of execution. We will cover the following:

+   - How to create multiple threads
+   - How to write and analyze divide-and-conquer algorithms that use threads to produce results more quickly (this chapter)
+   - How to coordinate access to shared objects so that multiple threads using the same data do not produce the wrong answer (Chapter 8)

A useful analogy is with cooking. A sequential program is like having one cook who does each step of a recipe in order, finishing one step before starting the next. Often there are multiple steps that could be done at the same time—if you had more cooks. But having more cooks requires extra coordination. One cook may have to wait for another cook to finish something. And there are limited resources: If you have only one oven, two cooks cannot bake casseroles at different temperatures at the same time. In short, multiple cooks present efficiency opportunities, but also significantly complicate the process of producing a meal.

Because multithreaded programming is so much more difficult, it is best to avoid it if you can. For most of computing’s history, most programmers wrote only sequential programs. Notable exceptions were as follows:

+   - Programmers writing programs to solve such computationally large problems that it would take years or centuries for one computer to finish. So they would use multiple computers together.
+   - Programmers writing systems such as an operating system where a key point of the system is to handle multiple things happening at once. For example, you can have more than one program running at a time. If you have only one processor, only one program can actually run at a time, but the operating system still uses