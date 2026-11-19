
in mathematics. We will see a lot more of the significance of mathematical functions on programmatic thinking in chapter 5.

Functional languages are typically more declarative than imperative languages. That is to say that you typically put more effort into describing what is to be done and a lot less in describing how it is to be done. For a language to be considered purely functional the key is that it not have a mutable state, at least not at a level that the programmer notices. What does this mean? It means that you have functions that take values and return values, but do not change anything else along the way. The only thing they do is give you back the result. In an imperative language, little traces of what has been done can be dropped all over the place. Certainly, functional programs have to be able to change memory, but they always clean up after themselves so that there is nothing left behind to show what they did and other than the final answer. Imperative programs can leave alterations wherever they want, and there is no stipulation that they set things back the way they found it. Supporters of functional programming often like to say that functional programs are cleaner. If you think of a program as being a person this statement makes for an interesting analogy. Were it to enter your room looking for something, you would never know, because the functional program would leave no trace of its passing. At the end, everything would be as it had started except that the function would have the result it was looking for. An imperative program entering your room might not change anything, but more than likely it would move the books around and leave your pillow in a different location. The imperative program would change the “state” of your room. The functional one would not.

Scala supports a functional style of programming, but does not completely enforce it. A Scala program can come into your room and it is easy to set it up so that it does not leave any trace behind, but if you want to leave traces behind you can. The purpose of this combination is to give you flexibility in how you do things. When a functional implementation is clean and easy you can feel free to use it. However, there are situations where the functional style has drawbacks and in those cases you can use an imperative style.

### 1.5.3 Object-Oriented Programming

Object-oriented programming is a relative newcomer to the list of programming paradigms. The basic idea of object-oriented programming first appeared in the SIMULA67 programming language. As the name implies, this dates it back to the 1960s. However, it did not gain much momentum until the 1980s when the Smalltalk language took the ideas further. In the 1990s, object-orientation really hit it big and now virtually any new language that is created and expects to see wide use will include object-oriented features.

The basic idea of object-orientation is quite simple. It is that data and the functions that operate on the data should be bundled together into things called objects. This idea is called encapsulation and we will discuss it a fair bit in Part II of this book. This might seem like a really simple idea, but it enables a lot of significant extras that do not become apparent until you have worked with it awhile.

Object-orientation is not really independent of the imperative and functional paradigms. Instead, object-oriented programs can be done in either a functional or an imperative style. The early object-oriented languages tended to be imperative and most of the ones in wide use today still are. However, there are a number of functional languages now that include object-oriented features.

Scala is a purely object-oriented language, a statement that is not true of many languages. What this means and the implications of it are discussed in detail in later chapters. For most of the first half of this book, the fact that Scala is object-oriented will not even be that significant to us, but it will always be there under the surface.

### 1.5.4 Logic Programming

The fourth programming paradigm is logic programming. The prime example language is Prolog. Logic programming is completely declarative. As the name implies, programs are written by writing logical statements. It is then up to the language/computer to figure out a solution. This is the least used of the paradigms. This is in large part because of significant performance problems. The main use is in artificial intelligence applications. There is some indication that logic programming could reappear in languages where it is combined with other paradigms, but these efforts are still in the early stages.

### 1.5.5 Nature of Scala

As was indicated in the sections above, Scala provides a mix of different paradigms. It is a truly hybrid language. This gives you, as the programmer, the ability to solve problems in the way that makes the most sense to you or that best suits the problem at hand. The Scala language directly includes imperative, functional, and object-oriented elements. The name Scala stands for Scalable Language, so it is not completely out of the question for them to add a library in the future that could support logic programming to some extent if a benefit to doing so was found.

## 1.6 End of Chapter Material

### 1.6.1 Summary of Concepts

- Computing has a much longer history than one might expect with roots in mathematics.
- Hardware is the term used for the actual machinery of a computer.
- Software is the term used for the instructions that are run on hardware. Individual pieces of software are often called programs.
- The act of writing instructions for a computer to solve a problem in a language that the computer can understand or that can be translated to a form the computer understands is called programming.
- Programming is very much an art form. There are many different ways to solve any given problem, and they can be arbitrarily complex. Knowing how to design good programs takes practice.
- There are four different broad types or styles of programming called paradigms.
  - The imperative programming paradigm is defined by explicit instructions telling the machine what to do and a mutable state where values are changed over time.
  - The functional paradigm is based on Church's lambda calculus and uses functions in a very mathematical sense. Mathematical functions do not involve a mutable state.
  - Object-orientation is highlighted by combining data and functionality together into objects.
  - Logic programming is extremely declarative, meaning that you say what solution you want, but not how to do it.
  - Scala is purely object-oriented with support for both functional and imperative programming styles.

### 1.6.2 Exercises

- 1. Find out some of the details of your computer hardware and software.
  - (a) Processor
    - i. Who makes it?
    - ii. What is the clock speed?
    - iii. How many cores does it have?
    - iv. How much cache at different cache levels? (optional)
  - (b) How much RAM does the machine have?
  - (c) How much non-volatile storage (typically disk space) does it have?
  - (d) What operating system is it running?
- 2. If you own a tablet computer, repeat exercise 1 for that device.
- 3. If you own a smartphone, repeat exercise 1 for that device.
- 4. Briefly describe the different programming paradigms and compare them.
- 5. List a few languages that use each of the different programming paradigms.
- 6. Do an Internet search for a genealogy of programming languages. Find and list the key languages that influences the development of Scala.
- 7. Go to a website where you can configure a computer (like http://www.dell.com). What is the maximum number of cores you can put in a PC? What about a server?
- 8. Go to http://www.top500.org, a website that keeps track of the 500 fastest computers in the world. What are the specifications of the fastest computer in the world? What about the 500th fastest?

### 1.6.3 Projects

- 1. Search on the web to find a list of programming languages. Pick two or three and write descriptions of the basic properties of each including when they were created and possibly why they were created.
- 2. Compare and contrast the following activities: planning/building a bridge, growing a garden, painting a picture. Given what little you know of programming at this point, how do you see it comparing to these other activities?
- 3. Make a timeline of a specific type of computer technology. This could be processors, memory, or whatever. Go from as far back as you can find to the modern day. What were the most significant jumps in technology and when did they occur?
