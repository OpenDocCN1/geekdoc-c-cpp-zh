**63.** A **cache** is a small amount of fast memory where frequently used data is stored temporarily.

**64.** **Call**; see **function call** or **call instruction**.

**65.** A **call instruction** is an assembly language instruction used to implement a **function call**. It saves the program counter on the stack and then transfers execution from the **calling function** to the **called function**.

**66.** A **called function** is a function that starts execution as the result of a **function call**. Normally, it returns to the **calling function** via a **return statement** when finished.

**67.** A **calling function** is a function that suspends execution as a result of a **function call**; the **called function** begins execution at the point of the function call.

**68.** The **carriage return** character is used to signal the end of a line of text. Also see **newline** in the index.

**69.** A function is said to be **case-sensitive** if upper- and lower-case letters are considered to be distinct.

**70.** A function is said to be **case-insensitive** if upper- and lower-case letters are considered to be equivalent. See **less_nocase** in the index.

**71.** To **catch an exception** means to handle an interruption in the normal flow control of a program, usually due to an error condition. An exception is generated via a **throw** statement, and can be caught in a function that has directly or indirectly called the function that threw the exception. The **catch** keyword is used in conjunction with **try**, which specifies a block of code to which a specific catch statement or statements may be applicable. A catch can specify the type of exceptions that it will handle, or can use “...” to specify that it will handle any and all exceptions.

**72.** A **char** is an integer variable type that can represent either one character of text or a small whole number. Both **signed** and **unsigned** chars are available for use as “really short” **integer variables**; a **signed char** can represent a number from –128 to +127, whereas an unsigned char can represent a number from 0 to 255. (In case you were wondering, the most common pronunciation of **char** has an “a” as in “married”, while the “ch” sounds like “K”. Other pronunciations include the standard English pronunciation of “char” as in overcooking meat, and even “car” as in “automobile”.)

**73.** A **char*** (pronounced “char star”) is a pointer to (i.e., the memory address of) a **char** or the first of a group of chars.

**74.** **cin** (pronounced “see in”) is a predefined **istream**; it gets its characters from the keyboard.

**75.** A **class** is a user-defined type; for example, std : :string is a class.

**76.** A **class designer** is a programmer who designs classes. Also see **application programmer**.

**77.** A **class implementation** tells the compiler how to implement the facilities defined in the **class interface**. It is usually found in an implementation file, which the compiler assumes has the extension .cpp.

**78.** A **class interface** tells the user of the class what facilities the class provides by specifying the class’s public member functions. The **class interface** also tells the compiler what data elements are included in objects of the class, but this is not logically part of the interface. A class interface is usually found in a **header file** - that is, one with the extension .h.