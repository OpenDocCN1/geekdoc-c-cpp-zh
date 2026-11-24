We have seen an example of this: the graphical interface classes in Chapters 13–16 provided an example. They isolate a “main program” (that is, the code you wrote) from the “off-the-shelf” GUI system: FLTK, Windows, Linux’s GUI, whatever. With this design we can use any I/O system.

Is this important? We think it is immensely so. First, it helps testing, and without systematic testing it is hard to be serious about correctness. Second, it offers portability. Consider the following scenario: You have started a small company and written your initial application for an Apple because you happen to like that computer. Now, your company is getting successful, and you notice that most of your potential customers run their programs on Windows machines and non-Mac Linux systems. What do you do? With the “simple” organization of the code with (Apple Mac) GUI commands scattered throughout your code, you must rewrite everything. That’s OK, because it (relying on ad hoc testing) probably has many hidden errors. But consider the alternative where the “main program” kept the GUI at arm’s length (to simplify systematic testing). Now you simply interface another GUI to your interface classes (the “translator” on the diagram) and keep most code unchanged across systems:

![](bbox=[0.2, 0.44, 0.75, 0.69])

Actually, this design is an example of the use of “thin” explicit interfaces to explicitly separate parts of a program. It is similar to the use of “layers” that we saw in §12.4. Testing really reinforces the desire to have a program partitioned into clearly delimited parts (with interfaces that we can use for testing).

# 26.3.5 Testing classes

Testing a class is technically unit testing, but since there are typically several member functions and some state involved, testing a class takes on aspects of system testing. This is even more true if the class we are trying to test is a base class,