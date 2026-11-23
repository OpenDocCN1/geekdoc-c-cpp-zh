
less specific type of declarative programming, compared to these examples, but it is still just an extension of ideas that are already quite common today.

## FUNCTIONAL PROGRAMMING IS A MINDSET

In the end, functional programming is a mindset. If you are willing to think in a certain way, it can offer you interesting solutions or at least food for thought, with a relevance to many practical aspects of programming today. You can do it in any programming language you want — well, almost. It should make your life easier and reduce the amount of code you need to write as well as the time to market for your next project and the maintenance efforts that come later.

Something that's sometimes criticized about functional programming is the fact that the approaches are not bound to the most performative ones you could use to solve any given problem. This may or may not be true for any given algorithm—language combination — it is, of course, hard to make a general statement about this. It's also difficult to judge given that an application of functional principles may enable you to utilize the processing resources provided by your machine more efficiently. The reality is that if a qualified person sat down and optimized each algorithm by hand, on a low-level, using C code or assembler instructions, then he could certainly make everything run more efficiently. But at some point in the past the majority of programmers started moving away from such approaches and using higher-level languages for most of the programming work they needed to do. They started looking at the time to market, the programmer's efficiency, as a higher priority than the creation of the perfect algorithm from a machine utilization point of view.

Of course these steps were made gradually. Perhaps somebody went from C to C++ first, assuming that the compiler would be almost as efficient for C++ as it was for C. Maybe they moved on to Java or .NET at some later point in time, where a virtual machine is the platform to program against, and just-in-time (JIT) compilers do the — hopefully efficient — job of translating to the native CPU code. The world gets more complicated then because while there's a potential performance loss in the additional translation work required, new possibilities are created at the same time, including those to translate an intermediate code binary file intelligently toward the precise processor and machine architecture used at runtime and applying any number of clever optimizations in the process.

Any kind of declarative programming is a logical next step in that sequence. You gain efficiency because the declarative languages allow you to specify the problems you're trying to solve, and the computer can help more with the solutions than it's allowed to in purely imperative programming scenarios. The quality of that help is eventually what decides the performance of the final result. But in today's complex world of hardware, multicore CPUs in machines and even on graphics cards, and different versions and architectures of CPUs with many important distinctions, it isn't hard to imagine that in the vast majority of cases a computer will make better choices — and much more quickly and efficiently than humans. For those edge cases where statistics fail, and for those perfectionists and control freaks among us, there's still the possibility of interfacing with code written directly in a low-level language.

The first priority today is to program efficiently. The second priority, however closely it may follow, is to write efficient programs.

## IS FUNCTIONAL PROGRAMMING IN C# A GOOD IDEA?

When all you have is a hammer, everything looks like a nail. Should programming languages be seen as general problem-solving devices that can be applied to any problem and, as a consequence, to any solution strategy? Or should they be viewed as tools that are good for particular tasks, and less good or even useless for others? Practical understanding of different programming languages, the driving factors that define their priorities, and the consequences of the design decisions seems to point quite clearly toward the “tool” understanding of programming languages. Functional programming is a good example to document this statement. Let’s face it: if you want to write some purely functional code, you’ll have a much easier time doing it with the help of a purely functional language — that is, one that has been created with the precise techniques in mind that you are going to employ. No surprise there, really.

In reality, it’s all about finding the best compromise. It is certainly a goal to strive for to understanding the specialties of different languages and to be able to make informed decisions about their applicability to a particular problem situation. But in most real-world projects, there are limits to the number of such choices you can reasonably make. Other programmers involved may not be familiar with the same subset of tools that you know. It pays in the long term to have some consistency across projects, because it keeps down maintenance effort. It also makes it easier to hire new people to support existing code bases. At the same time, programmers who restrict themselves to just one language will often miss important opportunities offered elsewhere. And they will never be seen by their bosses or clients as the final point of reference in what should be their area of expertise.

Knowing the pros and cons of using particular tools and approaches is important. You can have any number of reasons for a decision to make a move or to stay where you are, but if you find that a choice is right in front of you and you aren’t thinking about a decision, you are probably missing out.

## SUMMARY

Picking up functional programming while staying with C# as a language is a strategy that should be based on practical considerations. This book is not telling you that C# can do everything functional just as easily as LISP, or Haskell, or even F# on the same .NET platform. It can’t. Yes, you can do most things, but they are harder, more syntactically complex, and perhaps even more difficult to understand as a consequence. This book shows you how it works, what you can and cannot do, and where the limits are.

If you are a C# programmer and you have reasons why the adoption of a different or an additional programming language is not an option for yourself or your team, this book is for you. If you want to learn about functional programming on the basis of a language you’re already familiar with, this book is for you. And if you know functional programming and you’re wondering how you can go about explaining it to your imperative programmer friends, this book is also for you.

Does it make sense to program functionally in C#? Yes, for all sorts of reasons, it does. Read on.

## PART II
C# Foundations of Functional Programming

- CHAPTER 3: Functions, Delegates, and Lambda Expressions
- CHAPTER 4: Flexible Typing with Generics
- CHAPTER 5: Lazy Listing with Iterators
- CHAPTER 6: Encapsulating Data in Closures
- CHAPTER 7: Code Is Data

## Functions, Delegates, and Lambda Expressions

### WHAT'S IN THIS CHAPTER?

- Functions and methods
- Considerations for reuse
- Anonymous functions and lambda expressions
- Extension methods
- Referential transparency

Almost all programming languages have a means of defining blocks of code and of declaring certain execution sequences as belonging together, usually for the purpose of reusability as well as for structural and maintenance reasons. The details of these mechanisms vary considerably between languages.

### FUNCTIONS AND METHODS

C# is an object-oriented language. Not just that, it's a comparatively pure object-oriented language. The degree of object orientation can't really be measured, but different programming languages adhere to the ideas of certain programming philosophies to a certain extent, and rarely do they go all the way. In this case the interesting point is that C# doesn't allow any functions outside of classes. This is a big difference compared to C++ -- the first object-oriented programming language for many "mainstream" programmers -- which allows functions to live outside of classes, mainly for backward compatibility with C code. It can be argued that since C# supports classes with static members, and even fully static classes are supported since version 3.0, imperative code is simply hidden behind object-oriented terminology as needed. However, looking at the
