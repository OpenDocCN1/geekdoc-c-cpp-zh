When you installed Scala, a lot of different stuff was put into the install directory. That included a subdirectory called "bin" with different files in it for the different executables. If you are on a Windows machine, odds are that you installed the program in C:\Program Files\scala so the scala.bat file that you want to run is in C:\Program Files\scala\bin\scala.bat. You can type in that full command or you can add the bin directory to your PATH. To do this right click on the Computer and go to the Advanced Settings and change the Environment Variables.

Under Unix/Linux you can do this from the command-line. Odds are that Scala was installed in a directory called scala in your user space. To add the bin directory to your path you can do the following: 10

```
export PATH=$PATH:/home/username/scala/bin
```

Replace "username" with your username. To make it so that you do not have to do this every time you open a terminal, add that line to the .bashrc file in your home directory.

There are three ways in which the scala command can be used. If you just type in scala and press Enter you will be dropped into the Scala REPL (Read-Execute-Print Loop). This is an environment where you can type in single Scala commands and immediately see their values. This is how we will start off interacting with Scala and it is something that we will come back to throughout the book because it allows us to easily experiment and play around with the language. The fact that it gives us immediate feedback is also quite helpful.

To see how this works, execute scala. It should print out some information for you, including telling you that you can get help by typing in :help. It will then give you a prompt of the form scala>. If you type in :help you will see a number of other commands you could give that begin with a colon. At this time the only one that is significant to us is :quit, which we will use when we are done with the REPL and want to go back to the normal command prompt.

It is customary for the first program in a language to be Hello World. So as not to break with tradition, we can start by doing this now. Type the following after the scala> prompt.

```
println("Hello World!")
```

If you do this you will see that the next line prints out "Hello World!". This exercise is less than exciting in the REPL because it always prints out the values of things, but it is a reasonable thing to start with. It is worth asking what this really did. println is a function in Scala that tells it to print something to standard output and follow that something with a newline character. In this case, the thing that was printed was the string "Hello World!". You can make it print other things if you wish. One of the advantages of the REPL is that it is easy to play around in. Go ahead and test printing some other things to see what happens. We will come back and do a lot more with this in the next chapter.

The second usage of the scala command is to run small Scala programs as scripts. The term script is generally used in regards to short programs that perform specific tasks. There are languages that are designed to work well in this type of usage and they are often called scripting languages. The design of Scala makes it quite usable as a scripting language. Unlike most scripting languages, however, Scala also has many features that make it ideal for developing large software projects as well. To use Scala for scripting, simply type in a

10 This syntax assumes you are using the bash shell. If it does not work for you, you can do a little searching on the web for how to add directories to your path.