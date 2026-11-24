
## 1.7 Exercises

### 1.7.1 Multiple-choice questions

- (1) [Concept of programs]
  A concept sequence that is designed to solve a particular problem is called a ( ).
  - A) Document  B) Language  C) System  D) Program

- (2) [Concept of programs]
  Which of the following statements is correct? ( )
  - A) Algorithm + data structure = program  B) An algorithm is a program
  - C) A data structure is a program  D) An algorithm consists of data structures

- (3) [Concept of programs]
  Which of the following statements is wrong? ( )
  - A) Computers can recognize programs in hexadecimal code.
  - B) A collection of commands that can be executed sequentially is called a "program."
  - C) A "program" is a language we use to "communicate" with computers.
  - D) Computers can recognize machine language code in 0's and 1's.

- (4) [Concept of software]
  A piece of software consists of ( )
  - A) Algorithm and data      B) Program and data
  - C) Program and documents   D) Program, data, and documents

- (5) [Concept of debugging]
  What is the purpose of debugging? ( )
  - A) Diagnosing and correcting errors in programs
  - B) Finding as many errors as possible in programs
  - C) Finding and correcting all errors in programs
  - D) Determining the nature of errors in programs

- (6) [Concept of data structure]
  A data structure consists of three components, namely ( ).
  - A) Storage structure of data, relations between data, and their representations.
  - B) Logic structure of data, relations between data, and their representations.
  - C) Logic structure of data, relations between data, and their storage structure.
  - D) Logic structure of data, storage structure of data, and operations on data.

- (7) [Steps of problem-solving with computers]
  There are four major steps (1)~(4) in the process of problem-solving with computers. Please determine the correct order of them. ( )
  ① Debugging  ② Problem analysis  ③ Algorithm design  ④ Coding
  - A) ①②③④  B) ②③①④  C) ②③④①  D) ③②④①

- (8) [Flowcharts]
  A flowchart is a tool to describe algorithms. Standard flowcharts are constructed by a few basic shapes. Which of the following shape stands for input/output? ( )
  - A) Parallelogram B) Rectangle C) Ellipse D) Diamond

- (9) [Programming languages]
  Which of the following statements about programming languages is correct? ( )
  - A) High-level language is a natural language.
  - B) C is independent of platforms. C programs are platform-independent.
  - C) Machine languages are closely related to computer hardware. Programs in machine languages have better portability.
  - D) Programs must be translated before being executed on computers, regardless of which language they are written in.

- (10) [Programming languages]
  Which of the following statements is wrong about the characteristics of C? ( )
  - A) C has both merits of high-level languages and low-level languages and is highly efficient.
  - B) We can use C to write applications and system software.
  - C) Portability of C is poor.
  - D) C is a structured programming language.

- (11) [Program structure]
  Which of the following statements is correct? ( )
  - A) C program must use main as the name of its main function, starting from which the program is executed.
  - B) Users can use any function as the main function, starting from which the program is executed.
  - C) A C program is executed starting from the first function in the source file.
  - D) We can use different spelling forms of main (such as MAIN and Main) in the main function

- (12) [Control structure]
  Which of the following statements is wrong? ( )
  - A) Problems using the three fundamental structures can only solve simple problems.
  - B) A structured program is constructed by the three fundamental structures, namely sequential structure, branch structure, and loop structure.
  - C) C is a structured programming language.
  - D) The idea of modularization is recommended in structured programming.

- (13) [Compilation and linking]
  Which of the following statements is wrong?
  - A) Every executable statement and nonexecutable statement in a C program is converted to a binary machine instruction.
  - B) A C program must be compiled and linked to generate an executable binary machine instruction file.
  - C) A program written in C is called a source program. It is stored in a text file as ASCII code.
  - D) A source program in C is converted into an object program after compilation.

- (14) [Grammar rules]
  Which of the following statements is correct? ( )
  - A) C program must be stored in a single program file.
  - B) We can only write one statement in a line.
  - C) Comments in a C program must be at the beginning of the file or after statements.
  - D) The syntax of C is flexible. We can write a statement across multiple lines.

- (15) [Grammar rules]
  Which of the following statements is correct about comments in programs? ( )
  - A) Comments must be written between /* and */ or after //.
  - B) A comment must be in the front of or after the statement it explains.
  - C) We can write a comment in another comment.
  - D) Errors in comments lead to compilation errors.

- (16) [Grammar rules]
  The termination mark of statements in C is ( ).
  - A) , B) ; C) 。 D) 、

## 2 Algorithms

- Main contents
  - Concept of algorithms
  - Representation of algorithms
  - Effectiveness of algorithms
  - Universality of algorithms
  - Comprehensiveness of algorithms

- Learning objectives
  - Know concepts related to algorithms
  - Know the characteristics of computer algorithms
  - Know representations of algorithms
  - Know general procedures of algorithm design
  - Can design algorithms in top-down stepwise refinement method

> Donald Ervin Knuth once said, “Programs are like blue poems.” If that is true, then algorithms are the soul of these poems.

### 2.1 Concept of algorithms

#### 2.1.1 Algorithms in practice

Let us take a look at a real-life algorithm: ticket purchasing at the ticket office. When there was no internet, Mr. Brown had to buy train tickets at ticket offices when he needed to take business trips. The main procedures of purchasing tickets are shown in Figure 2.1, in which the key information includes the date, destination, train number, price, and fare. In fact, everything is done under certain conditions and through performing a series of operations. Algorithms are methods and procedures used to solve the problems.

- Case Study 1
  Purchasing tickets through ticket office
  - Step 1: The passenger provides information on trip date, destination, etc.
  - Step 2: The staff finds trains available on that day
  - Step 3: The passenger chooses a train and determines number of tickets to buy
  - Step 4: The passenger pays the fare and collects tickets

  Algorithms are methods and procedures used to solve problems.

Figure 2.1: Flow of purchasing tickets at the ticket office.

Nowadays, Mr. Brown can purchase tickets easily online. The main steps of online purchasing are shown in Figure 2.2. Compared with offline purchasing, online purchasing uses the same set of crucial information, except that we are dealing with computer systems instead of a human.

https://doi.org/10.1515/9783110692327-002

#### Case Study 2

#### Purchasing ticket online

- Step 1: Open the web page.
- Step 2: Choose "Book" in search page, input trip date, destination, etc.
- Step 3: Click "Book" in ticket booking page, choose a train to book ticket
- Step 4: Log in system (if you have an account)
- Step 5: Fill in passenger information, seat class, and submit the order
- Step 6: Pay ticket fare online
- Step 7: Choose ticket collection method

> Computers can partially simulate human minds. They are faster and more accurate.

Figure 2.2: Flow of purchasing tickets online.

Computers can partially simulate human minds. They can complete some tasks for our brains in a faster and more accurate manner. They liberate us from dull mental work. Nonetheless, they cannot, at least for now, solve problems on their own. Operations that computers can complete are determined by humans in advance.

Another example is setting up a washing machine. We set up a washing program and the machine executes corresponding operations after being started as shown in Figure 2.3. These operations that can be executed automatically by machines are programs. Note that programs are operations executed by programs, but algorithms are procedures humans or machines use to solve problems.

#### Case Study 3

#### Setting up a washing machine

- Medium water level
- Soak for 20 minutes
- Rinse once for 5 minutes
- Spin-dry for 3 minutes

> We can configure the steps in advance, then machines can automatically complete these operations once started.

Figure 2.3: Setting up a washing machine.

#### 2.1.2 Definition of algorithms

Through these examples, we should roughly understand what algorithms are by now. Algorithms can be considered as an entire solution consisting of basic operations and order of operations. We may also deem algorithms as finite, definite computation sequences designed under specific requirements to solve a certain type of problem. Definition of algorithms is given in Figure 2.4, in which computer algorithms mean algorithms that can be executed by computers. In other words, steps in computer algorithms are intentionally designed to conform to computer characteristics: operations should be simple to be executed repeatedly. Problem-solving
