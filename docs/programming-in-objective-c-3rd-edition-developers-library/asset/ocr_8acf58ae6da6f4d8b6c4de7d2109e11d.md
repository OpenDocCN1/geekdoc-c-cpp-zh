# Table 17.1 Choice of Methods for Allocating Objects

| Autoreleased Objects | Objects You Own |
|---|---|
| [NSMutableDictionary dictionary] | [NSMutableDictionary alloc] init] |
| [NSArray arrayWithObjects: o1, o2, ... nil] | [[NSArray alloc] initWithObjects: o1, o2, ... nil] |
| [UIImage imageWithData: o1, o2, ... nil] | [[UIImage alloc] initWithData: o1, o2, ... nil] |
| [NSString stringWithString: o1, o2, ... nil] | [[NSString alloc] initWithString: o1, o2, ... nil] |

# Finding Memory Leaks

As you develop more sophisticated applications you will find that you may end up in situations where your memory usage continues to grow as your application continues to execute. This can be caused by objects that you created but forgot to release. The problem is figuring out how to find those objects so you can correct the problem. By selecting the Analyze option from Xcode's Product menu, you can have your code analyzed for various problems. Among the things this analyzer is capable of detecting is simple memory leaks. For example, it can find an object you alloc'ed but forgot to release. So try that first.

If the analyzer doesn't help, you should learn how to use Instruments. Instruments is a very powerful tool that can, among other things, monitor your application's memory allocation while it's running and help track down memory leaks. Apple has a user guide for using Instruments that you can refer to in order to get started using this powerful tool.

# Garbage Collection

Up to this point in this book, you have been creating your programs to run in a memory-managed runtime environment. The memory-management rules summarized in the previous sections apply to such an environment, in which you deal with autorelease pools, issues related to retaining and releasing objects, and object ownership.

As of Objective C 2.0, an alternate form of memory management, known as garbage collection, became available. With garbage collection, you don't have to worry about retaining and releasing objects, autorelease pools, or retain counts. The system automatically keeps track of what objects own what other objects, automatically freeing (or garbage-collecting) objects that are no longer referenced as space is needed during the program's execution.

If things can be that simple, why didn't we just take advantage of garbage collection throughout this book and skip all the discussions about memory management? There are three reasons: First, even in an environment that supports garbage collection, it's best to know who owns your objects and to keep track of when you don't need them anymore. This will make you more meticulous about writing your code because you will understand the relationships of your objects to each other and their lifespan in your program.