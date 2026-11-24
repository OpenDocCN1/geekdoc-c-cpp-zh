
person or a processor of any kind. A program is written in a programming language, for execution by a computer.

1.1.4 The Problem-Solving phase focuses on understanding the problem and developing a general solution. The Implementation phase translates the algorithm into a computer program, and a Maintenance phase emphasizes the use and maintenance of a computer program.

1.1.5 A programming language has a very small vocabulary of words and symbols, and a very precise set of rules that specify the form and meaning of valid language constructs.

1.2.1 The compiler inputs a source program written in a high-level language, and outputs an equivalent program in machine language. Some compilers also output a listing, which is a copy of the source program with error messages inserted.

1.2.2 Compiler.

1.2.3 sequentially, conditionally, repetitively, and subprograms.

1.2.4 It will execute different statements depending on certain conditions.

1.2.5 The program repeats statements while a certain condition is met.

1.2.6 They allow us to write parts of a program separately.

1.3.1 The memory unit, the arithmetic/logic unit, the control unit, input devices, output devices, and auxiliary storage devices.

1.3.2 The memory unit holds data that is input to the program or the result of computation and the program instructions.

1.3.3 The central processing hardware.

1.3.5 (1) fetch an instruction, (2) the instruction is translated into control signals, (3) the control signals tell the computer how to execute the instruction, and (4) repeat this sequence starting at (1).

1.4.1 Use passwords that are difficult to guess, and change them periodically. Encrypt stored data. Ensure that data storage media are kept in a secure area.

1.5.1 Bjarne Stroustrup at Bell Laboratories.

1.5.2 When you see that a problem can be divided into pieces that may correspond to subproblems for which solutions are already known.

1.5.3 We break up a large problem into smaller pieces that we can solve individually to make it easier to handle.

1.5.4 The overall strategy of means-ends analysis is to define the ends and then to analyze your means of getting between them.

1.5.5 Merging solutions.

## Exam Preparation Exercises

- 1. Match the following terms to their definitions, given below:
  - a. Programming
  - b. Computer
  - c. Algorithm
  - d. Computer program
  - e. Programming language
  - f. Documentation
  - g. Information
  - h. Data
  - i. A programmable device that can store, retrieve, and process data.
  - ii. Information in a form a computer can use.
  - iii. A sequence of instructions to be performed by a computer.
  - iv. A set of rules, symbols, and special words used to construct a computer program.
  - v. Planning or scheduling the performance of a task or event.
  - vi. Any knowledge that can be communicated.
  - vii. The written text and comments that make a program easier for others to understand, use, and modify.
  - viii. A step-by-step procedure for solving a problem in a finite amount of time.

- 2. List the three steps in the problem-solving phase of the software life cycle.

- 3. List the steps in the implementation phase of the software life cycle.

- 4. If testing uncovers an error, to which step in the software life cycle does the programmer return?

- 5. Explain why the following series of steps isn't an algorithm, and then rewrite the steps to make a valid algorithm:
  - Wake up.
  - Go to school.
  - Come home.
  - Go to sleep.
  - Repeat from first step.

- 6. Match the following terms with their definitions, given here:
  - a. Machine language
  - b. Assembly language
  - c. Assembler
  - d. Compiler
  - e. Source program
  - f. Object program
  - i. A program that translates a high-level language into machine code.
  - ii. A low-level programming language in which a mnemonic is used to represent each of the instructions for a particular computer.
  - iii. The machine language version of a source program.
  - iv. A program that translates an assembly language program into machine code.
  - v. The language, made up of binary coded instructions, that is used directly by the computer.
  - vi. A program written in a high-level programming language.

- 7. What is the advantage of writing a program in a standardized programming language?

- 8. What does the control unit do?

- 9. The editor is a peripheral device. True or false?

- 10. Memory (RAM) is a peripheral device. True or false?

- 11. Is it a case of software piracy if you and a friend buy a piece of software together and install it on both of your computers? The license for the software says that it can be registered to just one user.

- 12. Match the following problem-solving strategies to the descriptions below:
  - a. Ask questions.
  - b. Look for things that are familiar.
  - c. Solve by analogy.
  - d. Means-ends analysis.
  - e. Divide and conquer.
  - f. Building-block approach.
  - g. Merging solutions.
  - i. Break up the problem into more manageable pieces.
  - ii. Gather more information to help you discover a solution.
  - iii. Identify aspects of the problem that are similar to a problem in a different domain.
  - iv. Combine the steps in two or more different algorithms.
  - v. Identify aspects of the problem that you've solved before.
  - vi. Join existing problem solutions together.
  - vii. Look at the input, output, and available operations and find a sequence of operations that transform the input into the output.

## Programming Warm-Up Exercises

- 1. In the following algorithm for making black-and-white photographs, identify the steps that are branches (selection), loops, or references to subalgorithms defined elsewhere.
  - a. Mix developer according to instructions on package.
  - b. Pour developer into tray.
  - c. Mix stop bath according to instructions on package.
  - d. Pour stop bath into tray.
  - e. Mix fixer according to instructions on package.
  - f. Pour fixer into tray.
  - g. Turn off white lights and turn on safelight.
  - h. Place negative in enlarger and turn on.
  - i. Adjust size of image and focus, and then turn off enlarger.
  - j. Remove one piece of printing paper from paper safe and place in enlarging easel.
  - k. Turn enlarger on for 30 seconds and then off.
  - l. Place paper in developer for 1 minute, stop bath for 30 seconds, and fixer for 1 minute.
  - m. Turn on white lights and inspect the first print, and then turn off white lights.
  - n1. If first print is too light: Remove one piece of paper from paper safe, place on easel, and expose for 60 seconds to create a too-dark print. Then place in developer for 1 minute, stop bath for 30 seconds, and fixer for 1 minute.
  - n2. If first print is too dark: Remove one piece of paper from paper safe, place on easel, and expose for 15 seconds to create a too-light print. Then place in developer for 1 minute, stop bath for 30 seconds, and fixer for 1 minute.
  - n3. If first print is about right: Remove one piece of paper from paper safe, place on easel, and expose for 60 seconds to create a too-dark print. Then place in developer for 1 minute, stop bath for 30 seconds, and fixer for 1 minute. Remove one piece of paper from paper safe, place on easel, and expose for 15 seconds to create a too-light print. Then place in developer for 1 minute, stop bath for 30 seconds, and fixer for 1 minute.
  - o. Analyze too-light and too-dark prints to estimate base exposure time, and then identify highlights and shadows that require less or more exposure and estimate the necessary time for each area.
  - p. Remove one piece of paper from paper safe, place on easel, and expose for base exposure time, covering shadow areas for estimated time, and then cover entire print except for highlight areas, which are further exposed as estimated. Then place print in developer for 1 minute, stop bath for 30 seconds, and fixer for 1 minute.
  - q. Analyze print from Step p and adjust estimates of times as appropriate.
  - r. Repeat Steps p and q until a print is obtained with the desired exposure.
  - s. Document exposure times that result in desired print.
  - t. Remove one piece of paper from paper safe, place on easel, and expose according to documentation from Step s. Then place in developer for 1
