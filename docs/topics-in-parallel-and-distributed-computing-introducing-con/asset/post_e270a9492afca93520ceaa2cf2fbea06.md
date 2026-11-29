
```
when 🚩 clicked
set stop to 0
go to x: 13 y: 157
wait until touching color [orange]
set stop to 1

when 🚩 clicked
repeat until stop = 1
  if on edge, bounce
  move 10 steps

when 🚩 clicked
forever if <touching paddle?> and <stop = 0>
  point in direction 180 - direction
  turn pick random -20 to 20 degrees
  move 5 steps
```

### FIGURE 2.4
Code for the Pong ball.

```
when 🚩 clicked
repeat until stop = 1
  set x to mouse x
```

### FIGURE 2.5
Code for the Pong paddle.

It is important to emphasize that this exercise depends on Scratch's arbitrary interleaving of concurrent code. As such, seemingly inconsequential modifications to the code can alter this interleaving in a way that may change, or even eliminate, the negative effects of the race condition. While this might take the instructor by surprise and result in a perceived loss of an educational opportunity, it need not be so. Rather, the instructor could take “correct” code, in which the arbitrary interleaving does not lead to any negative effects, and introduce a seemingly inconsequential change. For example, in the `initialization` code, swapping the first two statements, and/or adding a very short wait at the start, could produce the negative effect of a race condition. These kinds of changes can lead to striking surprises and learning opportunities for students.

## 2.3.3 BLOCKING AND NONBLOCKING COMMANDS

Scratch also provides an excellent context in which to explore the use and behavior of blocking versus nonblocking commands. Table 2.1 provides these commands. It is important to remind students that every time they use one of these commands, they must make a conscious decision of whether they want blocking or nonblocking behavior.

For the most part, the commands behave as one would expect. The blocking say and think commands will block for the specified number of seconds, while the nonblocking versions cause the text to be said or thought indefinitely while the rest of the code executes. (The text disappears only when another say or think command is executed to replace it.) The blocking play sound command waits until the sound has finished before proceeding to the next command, while the nonblocking version moves on to the next command immediately. Finally, in the blocking broadcast, the sending sprite waits for the receiving sprite’s when I receive block of code to complete execution before continuing, while the nonblocking version continues immediately.

### Table 2.1 Blocking and Nonblocking Versions of Commands in Scratch

| Blocking | Nonblocking |
| :--- | :--- |
| say <text> for <float> secs | say <text> |
| think <text> for <float> secs | think <text> |
| play sound <snd> until done | play sound <snd> |
| broadcast <msg> and wait | broadcast <msg> |

The broadcast commands are the primary mechanism for intersprite communication, and are an effective introduction to the PDC concept of interprocess communication. One interesting classroom exercise is to consider the code in Figure 2.6. Sprite 2 is waiting for the message “go”. Once the message has been

![](img/3a2b81c338fc85031426a5c50f88eb20_30_0.png)

### FIGURE 2.6
Code demonstrating the behavior of the blocking broadcast command.

received, sprite 2 enters a `forever if` loop. By way of explanation, consider how this code would look in pseudocode:

```
while True do
    if a > 5 then
        print "Boogety"
    end if
end while
```

So the `a > 5` question is asked repeatedly, forever, once the “go” message is received the first time. Even though the answer will always be `False`, the question is continually asked.

When we examine the code for sprite 1, it is apparent that it will never say “All done!” The first `broadcast go and wait` will never unlock, because sprite 2 will never stop asking if `a > 5`. The reminder, “forever never ends,” is helpful, and yet it is easy to forget in certain contexts.

Of course, a simple modification to sprite 1’s code can have a large effect. If the original code and the modified code are not shown side by side, some students may not notice the difference between the original code in Figure 2.6, and the modified code in Figure 2.7. In this modified code, the `nonblocking broadcast` command is used. Thus, even though “forever never ends,” sprite 1 does not wait for sprite 2 to finish, and so sprite 1 does indeed say “All done!” here.

Another interesting modification is to change sprite 1’s code such that `a` is set to 6. While some students may be fooled initially, this is of no consequence for whether or not “All done!” is said. The only difference is that with `a` set to 6, sprite 2 would say “Boogety!” repeatedly, forever.

## 2.3.4 SHARED AND PRIVATE VARIABLES

Scratch allows students to wrestle with the use of shared versus private variables as well. Shared variables are specified as available “for all sprites” at variable creation time, while private variables are “for this sprite only.”

### Sprite 1 (modified)

![](img/3a2b81c338fc85031426a5c50f88eb20_31_0.png)

### FIGURE 2.7
Code demonstrating the behavior of the nonblocking broadcast command.

One fun exercise in which both types of variables must be used effectively is in the creation of a “whack-a-mole” game. In the traditional carnival version of this game, a player uses a foam hammer to hit “moles” as they pop up from various holes and pop down those holes randomly and quickly. In this Scratch version, students add eight identical mole sprites arranged in two rows of four, with each assigned a key on the keyboard as shown in Figure 2.8.

The moles execute their code concurrently, each appearing and disappearing randomly and independently. Pressing a key while the corresponding mole is visible makes it immediately disappear and earns the player one point. Pressing a key while the corresponding mole is not visible results in a one-point penalty.

Scratch does not have a built-in mechanism for querying whether or not a sprite is visible. This means that each sprite must keep track of a Boolean variable indicating

![](img/3a2b81c338fc85031426a5c50f88eb20_31_1.png)

### FIGURE 2.8
Arrangement of moles and assigned keys for a whack-a-mole game.

its visibility status. Since each mole’s visibility status is independent of the visibility status of the other moles, this status must be maintained in a private variable. In contrast, variables such as the score counter and parameters controlling game difficulty should be shared by all moles. So these variables must be created as “for all sprites.”

While the game difficulty value does not change within a single game, it is worth-while pointing out to students that the shared score counter variable demonstrates a form of interprocess communication. Each sprite has access to this variable and can inform the other sprites that another “hit” has been registered by incrementing the variable. To push this interprocess communication even further, one could imagine an adaptive game in which sprites inform each other of player success via a score variable increase, which leads to increases in the shared difficulty parameter.

As in the blocking/nonblocking issue, it is important to instill in the students the fact that every time they create a new variable, they need to make an explicit decision about whether the variable should be shared or private. In short, if every sprite needs its own copy of some information, and that information need not be accessed by other sprites, then the variable should be private. Similarly, a shared variable can be used to enable all sprites to read, and perhaps write, some aspect of the current state.

## 2.4 CONCLUSION

To be a student of computing today requires learning core concepts of PDC. This applies not just to upper-level undergraduate majors, but also to introductory-level students and even nonmajors taking only a single computing course. This chapter has described in detail how to provide students with hands-on learning experiences in parallelism with the Scratch programming language. The experiences are designed to be accessible and interesting to any computing student, even at the lowest levels. For a computer science major, these experiences provide a foundation on which a more detailed study of parallelism can be based. For nonmajors, these experiences give a level-appropriate overview of several relevant issues in parallelism.

## REFERENCES

- [1] S. Bogarts, K. Burke, B. Shelburne, E. Stahlberg. Concurrency and parallelism as a medium for computer science concepts, in: Curricula for Concurrency and Parallelism Workshop at Systems, Programming, Languages, and Applications: Software for Humanity (SPLASH), Reno, NV, USA, October 2010.
- [2] S. Bogarts, K. Burke, E. Stahlberg. Integrating parallel and distributed computing into undergraduate courses at all levels, in: First NSF/TCPP Workshop on Parallel and Distributed Computing Education (EduPar-11), Anchorage, AK, 2011.
- [3] S. Bogarts, Hands-on exploration of parallelism for absolute beginners with Scratch, in: IPDPSW ’13: Proceedings of the 2013 IEEE 27th International Symposium on Parallel and Distributed Processing Workshops and PhD Forum, IEEE Computer
