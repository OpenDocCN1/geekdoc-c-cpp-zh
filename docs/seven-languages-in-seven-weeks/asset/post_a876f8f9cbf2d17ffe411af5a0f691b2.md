
Like Io, Armstrong's creation uses actors for concurrency. So message passing is a critical concept. You'll recognize Scala's message passing syntax, which is similar to Erlang's message passing. In Scala, an actor represents an object, backed by a thread pool. In Erlang, an actor represents a lightweight process. The actor reads inbound messages from a queue and uses pattern matching to decide how to process it.

## Reliability

Erlang does have traditional error checking, but in a traditional application, you'll see far less error handling than you would in a traditional fault-tolerant application. The Erlang mantra is "Let it crash." Since Erlang makes it easy to monitor the death of a process, killing related processes and starting new ones are trivial exercises.

You can also hot-swap code, meaning you can replace pieces of your application without stopping your code. This capability allows far simpler maintenance strategies than similar distributed applications. Erlang combines the robust "Let it crash" error strategies with hot-swapping and lightweight processes that you can start with minimal overhead. It's easy to see how some applications can run for years at a time without downtime.

So, the Erlang concurrency story is compelling. The important primitives—message passing, spawning a process, monitoring a process—are all there. The processes that you spawn are lightweight, so you don't have to worry about constrained resources in this area. The language is heavily slanted to remove side effects and mutability, and monitoring the death of a process is simple, even trivial. The combined package is compelling.

## Interview with Dr. Joe Armstrong

Through writing this book, I've had the chance to meet some of the people who I respect the most, at least, through email. Dr. Joe Armstrong, creator of Erlang and author of Programming Erlang: Software for a Concurrent World [Arm07], is high on that list for me. I finally got to have several conversations with Erlang's first implementor, who hails from Stockholm, Sweden.

> Bruce: Why did you write Erlang?
> Dr. Armstrong: By accident. I didn't set out to invent a new programming language. At the time we wanted to find a better way of writing the control software for a telephone exchange. I started fiddling around with Prolog. Prolog was fantastic but didn't do exactly what I wanted. So, I started messing around with Prolog. I thought, "I wonder what would happen if I changed the way Prolog does things?" So, I wrote a Prolog meta-interpreter that added parallel processes to Prolog, and then I added error handling mechanisms, and so on. After a while, this set of changes to Prolog acquired a name, Erlang, and a new language was born. Then more people joined the project, the language grew, we figured out how to compile it, we added more stuff and got some more users, and ....

> Bruce: What do you like about it the most?
> Dr. Armstrong: The error handling and on-the-fly code upgrade mechanisms and the bit-level pattern matching. Error handling is one of the least understood parts of the language and the part where it most differs from other languages. The whole notion of "nondefensive" programming and "Let It Crash," which is the mantra of Erlang programming, is completely the opposite of conventional practice, but it leads to really short and beautiful programs.

> Bruce: What is a feature you most would want to change, if you could do it all over again? (Alternatively, you could answer, what are the greatest limitations of Erlang?)
> Dr. Armstrong: This is a difficult question; I'd probably give different answers on different days of the week. It would be nice to add mobility to the language so we could send computations over the Net. We can do this in library code, but it's not supported in the language. Right now I think it would be really nice to go back to the roots of Erlang and add Prolog-like predicate logic to the language, a kind of new mixture of predicate logic plus message passing.

> Then there are a number of small changes that are desirable, adding hash maps, higher-order modules, and so on.

> If I were to do it all over again, I'd probably give a lot more thought to how we fit things together, such as how we run big projects with lots of code—how we manage versions of code, how we find things, how things evolve. When lots of code has been written, the programmer's job changes from writing fresh code to finding and integrating existing code, so finding things and fitting things together becomes increasingly important. It would be nice to integrate ideas from things like Git and Mercurial and type systems into the language itself so that we could understand how code evolves in a controlled manner.

> Bruce: What's the most surprising place you've ever seen Erlang used in production?
> Dr. Armstrong: Well, I wasn't actually surprised since I knew this was going to happen. When I upgraded my version of Ubuntu to Karmic Koala, I found a rather well-hidden Erlang ticking away in the background. This was to support CouchDB, which was also running live on my machine. This kind of sneaked in Erlang under the radar to 10 million machines.

In this chapter, we're going to cover some Erlang basics. Then, we'll put Erlang through its paces as a functional language. Finally, we'll spend some time with concurrency and some cool reliability features. Yes, friends, reliability can be cool.

## 6.2 Day 1: Appearing Human

Agent Smith is as a program that kills other programs, or simulated people, that disrupt the simulated reality known as the Matrix. The most basic trait that makes him dangerous is his ability to appear human. In this section, we're going to look at Erlang's ability to build general-purpose applications. I'm going to try my best to give you "normal." It's not going to be easy.

If you started this book as a pure object-oriented programmer, you may struggle a little bit, but don't fight it. You've already seen code blocks in Ruby, actors in Io, pattern matching in Prolog, and distributed message passing in Scala. These are foundational principles in Erlang. This chapter will start with another important concept. Erlang is the first of our functional languages. (Scala is a hybrid functional/object-oriented language.) To you, that means the following:

- Your programs are going to be built entirely out of functions, with no objects anywhere.
- Those functions will usually return the same values, given the same inputs.
- Those functions will not usually have side effects, meaning they will not modify program state.
- You will only be able to assign any variable once.

Living by the first rule is mildly challenging. Living by the next three can knock you down, at least for a little while. Know that you can learn to code this way, and the result will be programs that are built from the inside out for concurrency. When you remove mutable state from the equation, concurrency gets dramatically simpler.

If you paid close attention, you caught the word usually in the second and third rules. Erlang is not a pure functional language: it does allow a few exceptions. Haskell is the only pure functional language in this book. But you will get a strong flavor of functional-style programming, and you will code to these rules more often than not.

## Getting Started

I'm working with Erlang version R13B02, but the basic stuff in this chapter should work OK on any reasonable version. You'll get to the Erlang shell by typing erl (or werl on some Windows systems) at the command line, like this:

```
batate$ erl
Erlang (BEAM) emulator version 5.4.13 [source]
Eshell V5.4.13 (abort with ^G)
1>
```

We'll do most of our work there, early on, as with other chapters. Like Java, Erlang is a compiled language. You'll compile a file with c(filename). (you need the period at the end. You can break out of the console, or a loop, with Control+C. Let's get started.

## Comments, Variables, and Expressions

Let's get some of the basic syntax out of the way. Crack open the console, and type the following:

```
1> % This is a comment
```

That was simple enough. Comments start with a % and eat everything until the end of a line. Erlang parses a comment as a single space.

```
1> 2 + 2.
4
2> 2 + 2.0.
4.0
3> "string".
"string"
```

Each statement ends in a period. These are some of the basic types: strings, integers, and floats. Now, for a list:

```
4> [1, 2, 3].
[1,2,3]
```

As with the Prolog family of languages, lists are in square brackets. Here's a little surprise:

```
4> [72, 97, 32, 72, 97, 32, 72, 97, 97, 97].
"Ha Ha Ha".
```

So, a String is really a List, and Agent Smith just laughed at your mamma. Oh, those social skills. 2 + 2.0 tells us that Erlang does some basic type coercion. Let's try to break a line of code with a bad type:
