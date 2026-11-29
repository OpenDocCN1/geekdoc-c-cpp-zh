
Society, Washington, DC, USA, ISBN 978-0-7695-4979-8, 2013, pp. 1263-1268, doi: 10.1109/IPDPSW.2013.63.

[4] M. Rizvi, T. Humphries, D. Major, M. Jones, H. Lauzan, A CS0 course using Scratch, J. Comput. Sci. Coll. 26 (3) (2011) 19-27.

[5] S. Uladag, M. Karakus, S.W. Turner, Implementing IT0/CS0 with Scratch, App Inventor for Android, and Lego Mindstorms, in: Proceedings of the 2011 Conference on Information Technology Education, ACM, 2011, pp. 183-190.

[6] U. Wolz, H.H. Leitner, D.J. Malan, J. Maloney, Starting with Scratch in CS 1, in: ACM SIGCSE Bulletin, vol. 41, ACM, 2009, pp. 2-3.

[7] D. Ozoran, N.E. Cagiltay, D. Topalli, Using Scratch in introduction to programming, D.J. Malan, H.H. Leitner, Students, in: MEIUR2012, Antalya, Turkey, 2012.

[8] D.J. Malan, H.H. Leitner, Students, in: MEIUR2012, Antalya, Turkey, 2012.

[9] B. Harvey, J. Mönig, Bringing no ceiling to Scratch: can one language serve kids and computer scientists, Proc. Constructionism (2010).

[10] M. Resnick, J. Maloney, A. Monroy-Hernández, N. Rusk, E. Eastmond, K. Brennan, A. Millner, E. Rosenbaum, J. Silver, B. Silverman, et al., Scratch: programming for all, Commun. ACM 52 (11) (2009) 60-67.

[11] J. Maloney, M. Resnick, N. Rusk, B. Silverman, E. Eastmond, The Scratch programming language and environment, ACM Trans. Comput. Educ. 10 (4) (2010) 16.

[12] S. Cooper, W. Dann, R. Pausch, Alice: a 3-D tool for introductory programming concepts, J. Comput. Sci. Coll. 15 (4) (2000) 107-116. Consortium for Computing Sciences in Colleges.

[13] V. Allan, M. Kolesar, Teaching computer science: a problem solving approach that works, in: Proceedings of the National Educational Computing Conference, 1996, pp. 9-15.

[14] M. Badger, Scratch 1.4, Packt Publishing, 2009.

## Parallelism in Python for novices

### 3

Steven Bogaerts* and Joshua Stough†
DePauw University* Washington & Lee University†

**Relevant core courses:** CS0, CS1, CS2/DS.
**Relevant parallel and distributed computing topics:** Concurrency (C), Tasks and threads (A), Decomposition into atomic tasks (A), Performance metrics (C), Divide and conquer (parallel aspects) (A), Recursion (parallel aspects) (A), Sorting (A).
**Learning outcomes:** The student should be able to apply the demonstrated techniques to new computational problems, and generally be able to maintain intelligent conversation on parallel computing.
**Context for use:** The very early introduction of parallel computing techniques in computer science curricula and the reinforcement of concepts already covered in introductory curricula.

### 3.1 INTRODUCTION

This chapter provides practical advice and materials for instructors of novice programmers. The Python programming language and its multiprocessing module are used in a hands-on exploration of concepts of parallelism. The chapter starts with some background information, followed by specific materials and advice on how best to deliver them to students. Many of the code examples are available online [1], with more comments than are possible here.

### 3.2 BACKGROUND

This section provides information about the target audience, our goals for the reader, and our reasons for selecting particular tools.

#### 3.2.1 TARGET AUDIENCE OF THIS CHAPTER

This chapter is intended for instructors of novice programmers. We expect this will most typically be instructors of CS1, CS2, and introductory computational science courses with a programming component. Instructors of other courses may also find some components of this material helpful, at least to organize an overview for their students.

#### 3.2.2 GOALS FOR THE READER

Our goals for the reader are as follows:

- The reader will share in our experience of prerequisites, best practices, and pitfalls of working with the multiprocessing module and integrating it into existing courses.
- Through numerous demonstration materials and example in-class exercises, the reader will be able to write programs to customize course materials that use multiprocessing, including fork/join, message passing, resource sharing, and locks.
- The reader will have experience with many practical applications of parallelism, including searching, sorting, pipelining, Monte Carlo simulations, and image processing.

#### 3.2.3 TOOLS

#### Python

Python is an increasingly popular choice as a first programming language in computer science curricula. Its simple syntax allows students to quickly write interesting applications, minimizing the time spent on syntactic rules. For example, Python requires no variable type declarations, variables are dynamic and can hold any type, garbage collection is automatic, and there is no explicit memory management. Clearly, students should learn such traditional programming mechanics at some point, but we argue that to require very early examination of such topics (i.e., in CS1) delays the exploration of interesting applications, possibly to the point that some students lose interest and do not take further computer science courses. We believe that interesting introductory experiences can be created in any programming language, but Python's simplicity greatly facilitates this effort.

We use Python 2.x in this chapter since, at time of writing, many third-party libraries still support only Python 2.x, and most current Linux distributions and Mac OS releases use Python 2.x as a default. This is not a significant problem, however, as the code examples in this chapter are essentially the same in Python 2.x and Python 3.x.

#### The multiprocessing module

Within the Python community, there are many tools available for the exploration of parallelism, including process, Celery, MPI4Py, and Parallel Python [2]. Our primary need in this work is pedagogical clarity and ease of integration into existing courses, not all-out speed. For this reason we choose the multiprocessing module. This module is simpler than many other tools, features excellent documentation, and comes as standard with Python 2.6+.

One small downside of the multiprocessing module is that it is not compatible with IDLE, the integrated development environment (IDE) that comes with Python installations. The simplest work-around is to use a third-party IDE, such as Spyder [3], for which this is not an issue. A listing of IDEs is available through the Python.org website [4].

### 3.3 STUDENT PREREQUISITES

Here we discuss prerequisites for exploration of the multiprocessing module, in terms of both Python programming and a high-level overview of parallelism concepts. Some examples later in this chapter may have some additional prerequisites related to the area of application, as discussed in the context of those examples.

#### 3.3.1 MOTIVATING EXAMPLES INVOLVING PARALLELISM CONCEPTS

It is the experience of many instructors that students are not ready to absorb a new technique until it clearly solves a problem familiar to them. Fortunately for the introduction of concurrency and parallel computational techniques, every student will be very familiar with real-world situations that parallel and distributed computing thinking clearly addresses. Thus, even in spite of the inevitable difficulties with implementation details (ameliorated though they are through Python), the parallel and distributed computing teacher is gifted with students who have been primed for this topic by their experience. Here we address some broad themes that invoke parallelism, along with particular scenarios that might serve as motivation. Just as with all of computer science, parallel algorithms and organization mimic human solutions to real-world problems.

- Accelerating a large task by harnessing parallel hardware: Real-world experiences exemplifying this theme include a group assembling a puzzle or toy, band or choir practice, or even team sports. Among numerous computational examples involving this type of parallelism are animation (both film and video game), Internet search, and data mining.

- Communicating with remote entities that are inherently autonomous: Everyone has experience with the concept of process coordination through
