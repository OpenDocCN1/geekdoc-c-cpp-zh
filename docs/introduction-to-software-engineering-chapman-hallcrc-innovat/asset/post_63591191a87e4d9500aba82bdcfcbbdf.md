
8. A system will have two concurrently executing processes, A and B. Consider the requirements:

- a. Processes A and B will execute on different machines on a network.
- b. Processes A and B will communicate as little as possible.

Which of these two requirements is most consistent with the system having no single point of failure? Which is most consistent with a real-time performance requirement? Explain your answers.

9. Develop a Petri net for synchronization of the following tasks, which may occur concurrently:

- Task 1: Put on sock
- Task 2: Put on sock
- Task 3: Put on right shoe
- Task 4: Put on left shoe

The synchronization requirement is that at least one of tasks 1 and 2 must be complete before either task 3 or 4 can happen.

10. Same as question 9, except that both tasks 1 and 2 must be complete before either task 3 or 4 can happen.

11. Select a software package with which you are familiar. Use the software package to perform some operation that you have done many times before. While you are doing this, note the changes in the user interface, including any new screens or messages that might appear. Now write down a list of requirements that this software must have had. (Determination of a system's requirements from its performance without any existing requirements documents is part of a process called “reverse engineering.”)

12. Consider the state diagram given next. It is related to, but not identical with, the diagram given in Example 3.9. How can you determine if these requirements are inconsistent?

![](img/6aa418b527f154149be108dbc7a8d173_181_0.png)

## EXERCISES FOR THE MAJOR SOFTWARE PROJECT

- 1. Write a state diagram for the requirements of our continuing software project as they were developed in Section 3.18 and Summary of this chapter.
- 2. Write a decision table for the requirements of our continuing software project as they were developed in Section 3.18 and Summary of this chapter.
- 3. Write a Petri net for the requirements of our continuing software project as they were developed in Section 3.18 and Summary of this chapter.
- 4. Estimate the size of the requirements of our continuing software project as they were developed in Section 3.18 and Summary of this chapter, using the function point approach.
- 5. Consider the requirements for our continuing software project as they were developed in Section 3.18 and Summary of this chapter. Apply the suggestions in this chapter to reorganize the requirements to make the software architecture simpler.
- 6. Write a state diagram for the requirements of our continuing software project as they were developed in Section 3.18 and Summary of this chapter as they were modified in Exercise 5.

- 7. Write a decision table for the requirements of our continuing software project as they were developed in Section 3.18 and Summary of this chapter as they were modified in Exercise 5.
- 8. Write a Petri net for the requirements of our continuing software project as they were developed in Section 3.18 and Summary of this chapter as they were modified in Exercise 5.
- 9. Write a set of use cases for the requirements of our continuing software project as they were developed in Section 3.18 and Summary of this chapter.
- 10. Change the requirements to allow the software to have a web-based interface. Apply the ignorance hiding technique of Section 3.4.1 to analyze these new requirements. What sort of technology assessment must take place? Which existing requirements must be changed?
- 11. Develop a detailed project plan for the major software project we introduced in this chapter.
- 12. What attributes would you expect to have for a project that is attempting to complete our major project using an agile software process? Does your project team possess these attributes at this point in this course? Begin your answer by assessing your team's knowledge of the application domain.
- 13. This question considers the ramifications of a considerable change to the requirements. The first change is that the customer now wants a web-based user interface instead of one that is PC-based. Determine the changes to be made to the requirements to have a different type of user interface, with different issues in the possible configurations (multiple operating system versions on the PC, multiple browsers, and multiple versions of HTML and Java). What changes, if any, need to be made to the software development life cycle model or the requirements elicitation process?
- 14. This question considers the ramifications of a considerable change to the requirements. The second change is that the customer now wants to use a cloud for data storage instead of one that is PC-based. Determine the changes that need to be made to the requirements to have cloud storage for the data, with different issues in scalability and the size of the cloud that is needed for the project. Also, determine the changes that need to be made to the requirements in order to have cloud storage for the source code modules being analyzed, with different issues in scalability and the size of the cloud that is needed for the project. What changes, if any, need to be made to the software development life cycle model or the requirements elicitation process?
- 15. This question considers the ramifications of a considerable change to the requirements. This change is that the customer now wants to use open source software and the Linux environment as much as possible instead of one that is based on the Microsoft Windows environment. Determine the changes that need to be made to the requirements to do this. What changes, if any, need to be made to the software development life cycle model or the requirements elicitation process?

## Software Design

### 4.1 INTRODUCTION

It is essential to develop a model of a system before writing any software that will be used to control the system or to interact with it. Modeling the software is probably the hardest part of software design. Producing good software designs requires a considerable amount of practice, with a great deal of feedback on the quality of the designs with the resulting software products influencing the design of the next software system.

We view software design as an iterative process, with the goal being design improvement at each iteration. The purpose of this chapter is to discuss some basic principles that can guide the software design process. These principles will be illustrated by several examples.

You are undoubtedly aware that a fundamental change is taking place in the software industry. With the advent of cloud computing, software is not as tethered to particular servers as before. The notion of a computer itself is changing, moving from a powerful desktop or laptop that connects to a server as necessary, to much more ubiquitous devices such as smartphones and tablets, with cloud computing often added.

There also is heavy emphasis on object-oriented technology and software reuse. Some aspects of the object-oriented methodology are so different from corresponding issues in the traditional, still-common procedural approach to software design that they should be discussed separately. This is especially true in software design.

However, a considerable amount of current software engineering effort is still far more focused on requirements analysis, design, implementation, testing, and maintenance of programs that have been developed under the more familiar procedural approach rather than object-oriented techniques. Therefore, a software engineer must be familiar with designing both types of software systems. This presents a problem for the writer of a book on software engineering.

Our solution, and the one most appropriate for both the current software engineering world and that in the foreseeable future, is to use a hybrid approach that combines components that are written in either procedural or object-oriented languages. After all, an existing software module that performs a specific requirement well should not be rejected for potential reuse just because a new application is object oriented. The use of even larger-scale
