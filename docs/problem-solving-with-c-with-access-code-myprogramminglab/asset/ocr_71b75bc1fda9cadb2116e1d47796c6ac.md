![](bbox=[0.05, 0.03, 0.19, 0.15])

> Don't imagine you know what a computer terminal is. A computer terminal is not some clunky old television with a typewriter in front of it. It is an interface where the mind and the body can connect with the universe and move bits of it about.

DOUGLAS ADAMS, Mostly Harmless (the fifth volume in The Hitchhiker's Trilogy)

# INTRODUCTION

In this chapter we explain some additional sample C++ programs and present enough details of the C++ language to allow you to write simple C++ programs.

# PREREQUISITES

In Chapter 1 we gave a brief description of one sample C++ program. (If you have not read the description of that program, you may find it helpful to do so before reading this chapter.)

# 2.1 VARIABLES AND ASSIGNMENTS

> Once a person has understood the way variables are used in programming, he has understood the quintessence of programming.

E. W. DIJKSTRA, Notes on Structured Programming

Programs manipulate data such as numbers and letters. C++ and most other common programming languages use programming constructs known as variables to name and store data. Variables are at the very heart of a programming language like C++, so that is where we start our description of C++. We will use the program in Display 2.1 for our discussion and will explain all the items in that program. While the general idea of that program should be clear, some of the details are new and will require some explanation.

# Variables

A C++ variable can hold a number or data of other types. For the moment, we will confine our attention to variables that hold only numbers. These variables are like small blackboards on which the numbers can be written. Just as the numbers written on a blackboard can be changed, so too can the number held by a C++ variable be changed. Unlike a blackboard that might possibly contain no number at all, a C++ variable is guaranteed to have some value in it, if only a garbage number left in the computer memory by some previously run program. The number or other type of data held in a