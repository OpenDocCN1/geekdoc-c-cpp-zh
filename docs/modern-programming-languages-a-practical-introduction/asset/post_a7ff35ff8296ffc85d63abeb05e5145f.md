
also encourages an imperative style. It has many side-effecting expressions and several looping constructs. But you can get around that by avoiding side effects and always using recursion instead of loops. The result would be something like an ML program and not imperative at all. For example, the length method for the IntList class could have been written in a functional style like this:

```
public int length() {
    if (start == null) return 0;
    else return start.length();
}
```

It uses a length method for the ConsCell class, which might also have been written in a functional style:

```
public int length() {
    if (tail == null) return 1;
    else return 1 + tail.length();
}
```

The resulting implementation is still object oriented, but is now functional rather than imperative. It would be a good way to compute the length of a list in ML, but in Java it is unnatural. That is not to say that recursion is always unnatural in imperative languages. There are times when a recursive solution works out better, even in Java, and you will see examples in later chapters. But to use recursive functions in place of a simple counting loop in Java is just plain contrary.

## 13.5 About References and Pointers

The IntList class has a field called start, which is a reference to a ConsCell object. But what exactly is a reference? If you have previously used a language with pointers, like C or C++, you know the simple explanation for references: a reference is a pointer. A reference is the address of the piece of memory used for the object. Here again is the constructor for the IntList class:

```
public IntList(ConsCell s) {
    start = s;
}
```

What gets passed in parameter s is not the object itself—it is the address of the object. What gets stored in the local variable start is not a copy of the object—it is the address of the object. No copy of the object is made.

On the other hand, you will sometimes hear it said that Java is like C++, but without pointers. This is true, from a certain point of view. C and C++ have pointer operations that reveal the underlying representation of pointers as memory addresses. For example, in C and C++, if p is a pointer to an array element, then p+1 is a pointer to the next element in the array. That kind of operation exposes quite a bit of the machine-level, memory-address nature of C and C++ pointers. By contrast, there is very little you can do with a Java reference. You can use it to access the object's methods and variables, you can compare it with another reference for equality, you can pass it as a parameter or store it in a variable, but you certainly cannot do any arithmetic with it. A Java reference may be implemented as a pointer, but from the Java program's point of view it just functions as a unique identifier for an object. There is no way for a Java program to tell whether a reference is actually a pointer to the object. It might be a pointer to a pointer to the object, for example, or it might be an index into an array of objects.

This sometimes confuses people who already know C++ and are trying to learn Java. In C++, a local variable can be an object or it can be a pointer to an object. In Java, a local variable cannot be an object; it can only be a reference to an object. Java objects are never allocated in activation records.2 Here's a side-by-side comparison:

| C++ | Equivalent Java |
| :--- | :--- |
| `IntList* p;` | `IntList p;` |
| `p = new IntList(0);` | `p = new IntList(null);` |
| `p->length();` | `p.length();` |
| `p = q;` | `p = q;` |
| `IntList p(0);` | `No equivalent.` |
| `p.length();` | |
| `p = q;` | |

The first row shows both languages using the local variable p as a pointer to an object. The second row shows C++ using the local variable p as an actual object, which is not possible in Java. Notice that C++ has two selection operators: p->x selects method x when p is an actual object. Java has only one selection operator: p.x selects method x when p is a reference to an object.

## 13.6 Getting Started with a Java Language System

The interactive approach of ML language systems made it easy to experiment with small pieces of ML code in previous chapters. With most Java language systems it is not quite so easy. You must write a small program to test your code and print some results. This section describes how to write and run a Java program that produces some output.

You will need a Java language system to experiment with Java code and to solve the exercises. If you are reading this book as part of an organized course, your teacher may give you instructions for running Java on your local system. If not, or if you want your own copy, there are several good Java language systems available for free. The Web site for this book has up-to-date links for downloading suitable software for Windows, Mac, and Unix systems.

One easy-to-use standard system is the Java Development Kit provided by Sun Microsystems, Inc. The example below shows how to use the JDK to compile and run a simple Java program.

The JDK includes a variety of tools: a debugger, a disassembler, an applet viewer, and so on. But you will need only two tools for the exercises: the Java compiler, javac, and the Java launcher, java. You will see how to use these two tools in a moment, but first let's make a small program to try them out on.

To get output we will use a predefined Java object called System.out. It has two instance methods, print and println, which can be used for simple output. The first, System.out.print(x), simply prints out its parameter x. System.out.println(x) does the same thing, but starts a new line right after it. Here, for example, is a definition of a print method for the IntList class, so that an IntList knows how to print itself out:

```
/**
 * Print yourself to System.out.
 */
public void print() {
    System.out.print("[");
    ConsCell a = start;
    while (a != null) {
        System.out.print(a.getHead());
        a = a.getTail();
        if (a != null) System.out.print(", ");
    }
    System.out.println("]");
}
```

With that method added to the `IntList` class, all we need to test our code is a `main` method. A main method is a static, public method named `main` that takes an array of `String` values as a parameter. (The `String` values in that parameter are from the command line that runs the program. Ignore them for now.) The Java language system calls the `main` method to start the program when it is run. Here is a class named `Driver` that contains a main method for testing the `IntList` class:

```
public class Driver {
   public static void main(String[] args) {
      IntList a = new IntList(null);
      IntList b = a.cons(2);
      IntList c = b.cons(1);
      int x = a.length() + b.length() + c.length();
      a.print();
      b.print();
      c.print();
      System.out.println(x);
   }
}
```

Any class can have a main method. We could have added it to `IntList` or to `ConsCell`. But to keep separate things separate, we put it in a class of its own.

Now we only need to compile the three classes (`ConsCell`, `IntList`, and `Driver`) and then run the main method of the `Driver` class. If you are using the JDK tools, the first step is to save the three class definitions in three files in the same directory: `ConsCell.java`, `IntList.java`, and `Driver.java`. Be careful with the capitalization. The file names must match the class names exactly.

Now type the command `javac Driver.java`. This runs the Java compiler on `Driver.java` and, indirectly, on the other classes it needs (`ConsCell.java` and `IntList.java`). If everything was typed in correctly, there should be no errors and no output from this. If you now check the directory, you will find three new files, `ConsCell.class`, `IntList.class`, and `Driver.class`. These are the compiled Java files, which contain Java bytecode for the Java virtual machine (as was discussed back in Chapter 4).

Now you can run the program by typing the command `java Driver`. This launches the Java program by running the main method of the `Driver` class. The main method prints its output:

```
[]
[2]
[1, 2]
3
```

That's all there is to it.
