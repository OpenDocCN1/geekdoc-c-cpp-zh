After each line is displayed, test for whether either animal has reached or passed square 70. If so, display the winner and terminate the simulation. If the tortoise wins, display TORTOISE WINS!!! YAY!!! If the hare wins, display Hare wins. Yuck. If both animals win on the same tick of the clock, you may want to display the tortoise (the "underdog"), or you may want to display It's a tie. If neither animal wins, perform the loop again to simulate the next tick of the clock. When you're ready to run your app, assemble a group of fans to watch the race. You'll be amazed at how involved your audience gets!

# 8.29 (Card Shuffling and Dealing) Modify Fig. 8.12 to deal a five-card poker hand. Then modify class DeckOfCards of Fig. 8.11 to include methods that determine whether a hand contains

+   a) a pair
+   b) two pairs
+   c) three of a kind (e.g., three jacks)
+   d) four of a kind (e.g., four aces)
+   e) a flush (i.e., all five cards of the same suit)
+   f) a straight (i.e., five cards of consecutive face values)
+   g) a full house (i.e., two cards of one face value and three cards of another face value)

# 8.30 (Merging Arrays) Write a program to merge two arrays of the same size, sorted in ascending order. Test the program with relevant values.

# Special Section: Building Your Own Computer

In the next several problems, we take a temporary diversion from the world of high-level language programming to "peel open" a computer and look at its internal structure. We introduce machine-language programming and write several machine-language programs. To make this an especially valuable experience, we then build a computer (through the technique of software-based simulation) on which you can execute your machine-language programs.

# 8.31 (Machine-Language Programming) Let's create a computer called the Simplon. As its name implies, it's a simple machine, but powerful. The Simplon runs programs written in the only language it directly understands: Simplon Machine Language, or SML for short.

The Simplon contains an accumulator—a special register into which information is put before the Simplon uses it in calculations or examines it in various ways. All the information in the Simplon is handled in terms of words. A word is a signed four-digit decimal number, such as +3364, -1293, -0007 and +0001. The Simplon is equipped with a 100-word memory, and these words are referenced by their location numbers 00, 01, ... 99.

Before running an SML program, we must load, or place, the code into memory. The first instruction (or statement) of every SML program is always placed in location 00. The simulator will start executing at this location.

Each location in memory in SML occupies one word of the Simplon's memory (hence, instructions are signed four-digit decimal numbers). We shall assume that the sign on an SML instruction is always plus, but the sign of a data word may be either plus or minus. Each location in the Simplon's memory may contain an instruction, a data value used by a program or an unused (and hence undefined) area of memory. The first two digits of each SML instruction are the operation code specifying the operation to be performed. SML operation codes are summarized in Fig. 8.31.

The last two digits of an SML instruction are the operand—the address of the memory location containing the word to which the operation applies. Let's consider several simple SML programs. The first SML program (Fig. 8.32) reads two numbers from the keyboard, then computes and displays their sum. The instruction +1007 reads the first number from the keyboard and places it into location 07 (which has been initialized to 0). Then instruction +1008 reads the next number into location 08. The load instruction, +2007, puts the first number into the accumulator, and the add instruction, +3008, adds the second number to the number in the accumulator. All SML arith-