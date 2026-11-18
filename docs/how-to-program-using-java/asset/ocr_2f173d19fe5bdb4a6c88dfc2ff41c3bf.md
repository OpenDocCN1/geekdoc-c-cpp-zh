```
public class CLATest
{
    public void printTwoCLAs (String cla[])
    {
        System.out.println ("First argument is : " + cla[0]);
        System.out.println ("Second argument is : " + cla[1]);
    }

    public static void main (String args[])
    {
        CLATest ct = new CLATest ();
        ct.printTwoCLAs (args);
    }
}
```

Here we simply take the first two elements of the command line argument list and print them out with an appropriate message. For the purposes of this and subsequent chapters, the notation for obtaining separate elements of a list is:

```
name[element-1]
```

So above, the list is called cla, and the first element is accessed by using the value 0 (1-1). Remember what we said in the first chapter about computers counting from 0? Java programs always count this sort of list from 0.

This program is extremely limited, and it is easy to see why. It is left entirely up to the user to ensure that the correct number of command line arguments is supplied. You can try experimenting with the program yourself to see what happens when they don't: any fewer than two and the interpreter complains, and the program stops running before it can do anything useful. Any more than two and the arguments from three upwards are discarded without warning.1

The list of command line arguments can have any name the programmer chooses. This program used cla as the name, but it is more usual to use args (short for arguments) which is what we will do for the rest of the book. You might also find C or C++ programmers who insist on using argv as the name for the list since this is what C and C++ use for the same thing. It's another style thing.

Let's try another, slightly more useful, example which uses exactly the same principles as the nonsence example above. In the last chapter we encountered Bruce's Sign class, which allowed Bruce to set a message for the sign to display. The version we have seen was extremely inflexible, in that the message has to be hard-wired into the source code before compilation. That is not ideal, especially for a novice user has to run such a program. So it makes sense to incorporate the command line argument input idea into this program.

The only change necessary is to read the message from the command line arguments list rather than a pre-programmed value. Assuming the message is passed as the first (and probably only) argument and that the list of arguments is given the customary name args, the relevant code would be:

```
bruceSign.setMessage (args[0]);
```

1 These arguments are still there, of course. It's just that we're not doing anything with them. Later on we'll see how to check the number of arguments supplied, and how to display error messages if this number is not as expected.