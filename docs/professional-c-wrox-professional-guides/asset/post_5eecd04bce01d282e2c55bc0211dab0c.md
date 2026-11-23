
```cpp
JNIEXPORT void JNICALL Java_HelloCpp_callCpp(JNIEnv* env, jobject javaObj)
{
    std::cout << "Hello from C++!" << std::endl;
}
```

Code snippet from JNI/HelloCpp.cpp

Compiling this code into a library depends on your environment, but you will most likely need to tweak your compiler's settings to include the JNI headers. Using the GCC compiler on Linux, your compile command might look like this:

```
g++ -shared -I/usr/java/jdk/include/ -I/usr/java/jdk/include/linux HelloCpp.cpp \
-o hellocpp.so
```

The output from the compiler is the library used by the Java program. As long as the shared library is somewhere in the Java class path, you can execute the Java program normally:

```
java HelloCpp
```

You should see the following result:

> Hello from Java!
> Hello from C++!

Of course, this example just scratches the surface of what is possible through JNI. You can use JNI to interface with OS-specific features or hardware drivers. For complete coverage of JNI, you should consult a Java text.

## Mixing C++ with Perl and Shell Scripts

C++ contains a built-in general-purpose mechanism to interface with other languages and environments. You've already used it many times, probably without paying much attention to it — it's the arguments to and return value from the main() function.

C and C++ were designed with command-line interfaces in mind. The main() function receives the arguments from the command line, and returns a status code that can be interpreted by the caller. In a scripting environment, arguments and status codes from your program can be a powerful mechanism that allows you to interface with the environment.

## Scripting versus Programming

Before delving into the details of mixing C++ and scripts, consider whether your project is an application or a script. The difference is subtle and subject to debate. The following descriptions are just guidelines. Many so-called scripts are just as sophisticated as full-blown applications. The question isn't whether or not something can be done as a script, but whether or not a scripting language is the best tool.

An application is a program that performs a particular task. Modern applications typically involve some sort of user interaction. In other words, applications tend to be driven by the user, who directs the application to take certain actions. Applications often have multiple capabilities. For example, a user can use a photo editing application to scale an image, paint over an image, or print an image. Most of the software you would buy in a box is an application. Applications tend to be relatively large and often complex programs.

A script generally performs a single task, or a set of related tasks. You might have a script that automatically sorts your email, or backs up your important files. Scripts often run without user interaction, perhaps at a particular time each day or triggered by an event, such as the arrival of new mail. Scripts can be found at the OS level (such as a script that compresses files every night) or at the application level (such as a script that automates the process of shrinking and printing images). Automation is an important part of the definition of a script — scripts are usually written to codify a sequence of steps that a user would otherwise perform manually.

Now, consider the difference between a scripting language and a programming language. Not all scripts are necessarily written in scripting languages. You could write a script that sorts your email by using the C programming language, or you could write equivalent script by using the Perl scripting language. Similarly, not all applications are written in programming languages. A suitably motivated coder could write a web browser in Perl if she really wanted to. The line is blurry.

In the end, what matters most is which language provides the functionality you need. If you are going to be interacting extensively with the operating system, you might consider a scripting language because scripting languages tend to have better support for OS interaction. If your project is going to be larger in scope and involve heavy user interaction, a programming language will probably be easier in the long run.

## Using Scripts

The original Unix OS included a rather limited C library, which did not support certain common operations. Unix programmers therefore developed the habit of launching shell scripts from applications to accomplish tasks that should have had API or library support.

Today, many of these Unix programmers still insist on using scripts as a form of subroutine call. Usually, they execute the system() C library call with a string which is the script to execute. There are significant risks to this approach. For example, if there is an error in the script, the caller may or may not get a detailed error indication. The system() call is also exceptionally heavy-duty, since it has to create an entire new process to execute the script. This may ultimately be a serious performance bottleneck in your application.

In general, you should explore the features of the C++ library to see if there are better ways to do something. There are some platform-independent wrappers around a lot of platform-specific libraries; for example, the `Boost <filesystem>` library. Concepts like launching a Perl script by using system() to process some textual data may not be the best choice. Using techniques like the regular expression library of C++11 might be a better choice for your string processing needs.

## A Practical Example — Encrypting Passwords

Assume that you have a system that writes everything a user sees and types to a file for auditing purposes. The file can be read only by the system administrator so that she can figure out who to blame if something goes wrong. An excerpt of such a file might look like this:

```
Login: bucky-bo
Password: feldspar
bucky-bo> mail
bucky-bo has no mail
bucky-bo> exit
```

While the system administrator may want to keep a log of all user activity, she may wish to obscure everybody's passwords in case the file is somehow obtained by a hacker. A script seems like the natural choice for this project because it should happen automatically, perhaps at the end of every day. There is, however, one piece of the project that might not be best suited for a scripting language. Encryption libraries tend to exist mainly for high-level languages such as C and C++. Therefore, one possible implementation is to write a script that calls out to a C++ program to perform the encryption.

The following script uses the Perl language, though almost any scripting language could accomplish this task. If you don't know Perl, you will still be able to follow along. The most important element of Perl syntax for this example is the ~ character. The ~ character instructs the Perl script to shell out to an external command. In this case, the script will shell out to a C++ program called encryptString.

> Launching an external process causes a big overhead because a complete new process has to be created. You shouldn't use it when you need to call the external process often. In this password encryption example, it is OK, because you can assume that a log file will only contain a few password lines.

The strategy for the script is to loop over every line of a file looking for lines that contain a password prompt. The script will write a new file, userlog.out, which contains the same text as the source file, except that all passwords are encrypted. The first step is to open the input file for reading and the output file for writing. Then, the script needs to loop over all the lines in the file. Each line in turn is placed in a variable called $line.

```
open (INPUT, "*userlog.txt*") or die "Couldn't open input file";
open (OUTPUT, "*userlog.out*") or die "Couldn't open output file";
while ($line = <INPUT>) {
```

Next, the current line is checked against a regular expression to see if this particular line contains the Password: prompt. If it does, Perl will store the password in the variable $1.

```
if ($line =~ m/^Password: (.*)/) {
```
