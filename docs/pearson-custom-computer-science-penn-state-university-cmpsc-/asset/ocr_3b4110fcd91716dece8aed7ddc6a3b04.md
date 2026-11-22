# Checkpoint

+   21 Is the following assignment statement valid or invalid? If it is invalid, why?
+   72 = amount;

+   22 How would you consolidate the following definitions into one statement?
+   int x = 7;
+   int y = 16;
+   int z = 28;

+   23 What is wrong with the following program? How would you correct it?
+   ```cpp
+   #include <iostream>
+   using namespace std;
+   int main()
+   {
+       number = 62.7;
+       double number;
+       cout << number << endl;
+       return 0;
+   }
+   ```

+   24 Is the following an example of integer division or floating-point division? What value will be stored in portion?
+   portion = 70 / 3;

# 15 Comments

**CONCEPT:** Comments are notes of explanation that document lines or sections of a program. Comments are part of the program, but the compiler ignores them. They are intended for people who may be reading the source code.

It may surprise you that one of the most important parts of a program has absolutely no impact on the way it runs. In fact, the compiler ignores this part of a program. Of course, I’m speaking of the comments.

As a beginning programmer, you might be resistant to the idea of liberally writing comments in your programs. After all, it can seem more productive to write code that actually does something! It is crucial, however, that you develop the habit of thoroughly annotating your code with descriptive comments. It might take extra time now, but it will almost certainly save time in the future.

Imagine writing a program of medium complexity with about 8,000 to 10,000 lines of C++ code. Once you have written the code and satisfactorily debugged it, you happily put it away and move on to the next project. Ten months later you are asked to make a modification to the program (or worse, track down and fix an elusive bug). You open the file that contains your source code and stare at thousands of statements that now make no sense at all. If only you had left some notes to yourself explaining the program’s code. Of course it’s too late now. All that’s left to do is decide what will take less time: figuring out the old program or completely rewriting it!