# **THEORETICAL FOUNDATIONS** Binary Representation of Data, continued

letters that form the word *tack* have different meanings depending on whether you are talking about upholstery, sailing, sewing, paint, or horseback riding). The point is that patterns of bits by themselves are meaningless. Rather, it is the way in which the patterns are used that gives them their meaning. That's why we combine data with operations to form meaningful objects. Fortunately, we no longer have to work with binary coding schemes. Today, the process of coding is usually just a matter of writing down the data in letters, numbers, and symbols. The computer automatically converts these letters, numbers, and symbols into binary form. Still, as you work with computers, you will continually run into numbers that are related to powers of 2--numbers such as 256, 32,768, and 65,536. They are reminders that the binary number system is lurking somewhere in the background.

# **QUICK CHECK**

+   1.1.1 What do we call a sequence of instructions that is executed by a computer? (p. 2)
+   1.1.2 Is a computer capable of analyzing a problem to come up with a solution? (p. 3)
+   1.1.3 How does an algorithm differ from a computer program? (p. 4)
+   1.1.4 Describe the three important phases of the waterfall model we must go through to write a sequence of instructions for a computer. (pp. 3–4)
+   1.1.5 How does a programming language differ from a human language? (p. 5)
+   1.1.6 What are the three phases of the software life cycle? (pp. 3–4)

Answers to Quick Check questions are given at the end of each chapter.

# ## 1.2 How Does a Computer Run a Program?

In the computer, all data, whatever its form, is stored and used in binary codes—that is, as strings of 1s and 0s. Instructions and data are stored together in the computer's memory using these binary codes. If you were to look at the binary codes representing instructions and data in memory, you could not tell the difference between them; they are distinguished only by the manner in which the computer uses them. This scheme makes it possible for the computer to process its own instructions as a form of data.

# **Machine language**

The language made up of binary-coded instructions that's used directly by the computer.

# **Assembly language**

A low-level programming language in which a mnemonic is used to represent each of the machine language instructions for a particular computer.

When computers were first developed, the only programming language available was the primitive instruction set built into each machine, the machine language, or *machine code*.

Even though most computers perform the same kinds of operations, their designers choose different sets of binary codes for each instruction. Thus the machine code for one computer is not the same as the machine code for another computer.

When programmers used machine language for programming, they had to enter the binary codes for the various instructions, a tedious process that was prone to error. Moreover, their programs were difficult to read and modify. In time, *assembly languages* were developed to make the programmer's job easier.