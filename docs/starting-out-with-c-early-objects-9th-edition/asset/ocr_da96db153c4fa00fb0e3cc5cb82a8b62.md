# # 14.7 The Towers of Hanoi

**CONCEPT:** There are problems that have simple recursive solutions but that are otherwise very difficult to solve.

The Towers of Hanoi is a game that is often used in computer science textbooks to illustrate the power of recursion. The game uses three pegs and a set of disks of different sizes with holes through their centers. The game begins with all of the disks stacked on the first of the three pegs, as shown in Figure 14-5.

Figure 14-5 The pegs and disks in the Towers of Hanoi game

![](bbox=[0.2, 0.37, 0.8, 0.54])

The object of the game is to move all the disks from the first peg to the third, while abiding by the following rules:

+   - All disks must rest on a peg except while being moved.
+   - Only one disk may be moved at a time.
+   - No disk may be placed on top of a smaller disk.

Let us look at some examples of how the game is played. The simplest case is when there is only one disk: in this case, you solve the game in one move, by moving the disk from peg 1 to peg 3.

If you have two disks, you can solve the game with three moves:

+   1. Move a disk from peg 1 to peg 2 (it must be the top one).
+   2. Move a disk from peg 1 to peg 3.
+   3. Move a disk from peg 2 to peg 3.

Notice that although the object of the game is to move the disks from peg 1 to peg 3, it is necessary to use peg 2 as a temporary resting place for some of the disks. The complexity of the solution increases rapidly as the number of disks to be moved increases. Moving three disks requires seven moves, as shown in Figure 14-6.