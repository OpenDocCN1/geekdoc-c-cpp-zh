```
telnet login: gph
Password: <password>
Last login : Wed May 28 20:04:53 on tty4
telnet$
```

Assuming the username and password are entered correctly, the user now has access to the system (hence the prompt is displayed). If, however, the credentials are incorrect in any way, the console would look something like this:

```
telnet login: gph
Password: <password>
Login: incorrect
login:
```

So, it is easy to make an interactive program fault-tolerant without the need to terminate it at the first sign of a problem. In the above case, the program simply prompts for a username and password again after displaying an error message. If such a program were, for any reason, non-interactive, it would be much harder to incorporate the same level of fault-tolerance, and in fact it would probably be easier (though more tedious) to display an error message and terminate the program immediately.

There is no reason why a program cannot benefit from both command line arguments and user input. For example, there are text processors which take the name of the file to be processed as a command line argument, and if the text contains a mistake, the user is prompted to enter the correct text.

# Using command line arguments in Java programs

As with many things in programming, command line arguments are easy to use, but rather tricky to use correctly. In the dir example above, each argument needs to be identified, its function invoked, and the result combined with the rest of the output to give the user what they expect. Java is no different in this respect; it is down to the programmer to perform checks on the arguments and have the program perform accordingly; there is no magic involved.

Believe it or not, you have been specifying command line arguments since the very first program you wrote. They are hidden away in the declaration of the main method:

```
public static void main (String args[])
```

You should be familiar with this line by now since every executable Java program contains this line, in exactly this form. Up to now, the String args[] part has been a mystery to you, but this actually specifies the list of command line arguments provided to the program at the command line. The square brackets tell the compiler to expect a list (known as an array), which we will look at in more depth in Chapter 17), and this list contains objects of type String. A simple example would be helpful at this point:

```
/* CLatest.java - a nonsense example demonstrating CLAs.
 Author     : GPH
 Date       : 28th May 2003
 Tested on  : Linux (Red Hat 8.0), JDK 1.4.1
 */
```