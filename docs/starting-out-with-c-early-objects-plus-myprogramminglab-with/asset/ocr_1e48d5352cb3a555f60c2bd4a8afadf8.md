NOTE: You might have noticed in the output that for some months, such as months 5 and 6, the interest amount plus the principal amount does not add up to the monthly payment amount. Also, for some months, the previous balance minus the principal paid does not exactly equal the new balance. These problems are due to round-off error, which is caused by a disparity between the precision of a value a computer stores internally and the precision of the value it displays. Do not worry about this for now. You will learn later how to deal with this.

# Testing the Program

Testing the program has been left as an exercise for you to do. Use what you learned in Section 5.13 about developing good test cases to develop a set of cases you can use to test Program 5.25. The program runs correctly except for one special case, where it fails. The program design failed to realize the need to handle this special case differently than it handles other data. Try to come up with input data for a test case that reveals the error. Then, once you have identified the problem, see if you can revise the program to fix it. A corrected version of Program 5-25 can be found in the pr5-25B.cpp file of the Chapter 5 programs folder on the book's companion website.

# Lightening Lanes Case Study

The following additional case study, which contain applications of material introduced in Chapter 5, can be found on the book's companion website.

On Tuesday afternoons, Lightning Lanes Bowling Alley runs a special class to teach children to bowl. Each lane has an instructor who works with a team of four student bowlers and instructs them as they bowl three lines (i.e., games). The management of Lightning Lanes has asked you to develop a program that will report each student's three-game average score and compare it to the average score they bowled the previous week. In this way, the students can see how much they are improving. The program will use looping structures and data validation techniques learned in Chapter 5.

# 5.15 Tying It All Together: What a Colorful World

In Chapter 5's Tying It All Together section we'll take a look at how to use the looping constructs you learned about in this chapter, along with colorful output characters, to create interesting screen displays.

All the C++ programs you have seen so far produce output that is white on a black background. This is because they use the standard C++ iostream libraries, which can only display output in these two colors. However, C++ compilers provide other libraries you can use to call operating system functions that can display output in many colors. Because these libraries are tailored to specific operating systems, programs that use them will only run on the system they were written for.

Here is how to use Microsoft Windows functions to create programs with colorful output that can run on Windows 2000 and newer operating systems.