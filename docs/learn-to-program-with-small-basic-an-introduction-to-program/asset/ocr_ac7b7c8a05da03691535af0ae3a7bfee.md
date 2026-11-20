This subroutine checks the distance between the center of an apple (whose index is given by aplNum) and the center of the cart. If the apple is within 20 pixels from the cart’s center, the subroutine sets gotIt to 1. Otherwise, it sets gotIt to 0.

The game is now complete, and you can play it! Maybe you’ll catch enough apples for an apple pie.

# TRY IT OUT 15-6

Currently, the Catch Apples game runs forever. Think of a way to end the game, and then implement it. Can you think of some other ways to improve the game? Maybe you could give the player more points if they catch a big apple! What about the statement to move the cart inside the while loop? Can you move this statement to a new MouseMove event handler?

# Programming Challenges

If you get stuck, check out http://nostarch.com/smallbasic/ for the solutions and for more resources and review questions for teachers and students!

+   1. Write a program that simulates rolling a die. Make the program roll a die 10,000 times and keep track of how many times each number appears. A sample run of the program follows. Hint: use an array named dice that has six elements. If you get 1 in a roll, increment dice[1]. If you get 2, increment dice[2], and so on.

| Num | Count | Probability |
| --- | --- | --- |
| 1 | 1640 | 0.164 |
| 2 | 1670 | 0.167 |
| 3 | 1638 | 0.1638 |
| 4 | 1684 | 0.1684 |
| 5 | 1680 | 0.168 |
| 6 | 1688 | 0.1688 |

+   2. Open the file PinBall.sb in this chapter’s folder. This program simulates a pinball machine. As shown in the following illustration, the ball is dropped at the top of the machine. As it rolls down, it strikes fixed pins and bounces to the left or to the right in a random fashion. At the end, the ball lands in one of the seven pockets. The program drops the ball 10,000 times and counts the number of times it lands in each pocket. Study the program and explain how it works.