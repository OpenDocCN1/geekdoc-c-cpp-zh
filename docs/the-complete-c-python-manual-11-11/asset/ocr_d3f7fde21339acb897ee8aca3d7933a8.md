# # Using Comments

While comments may seem like a minor element to the many lines of code that combine to make a game, application or even an entire operating system, in actual fact they're probably one of the most important factors.

# ## THE IMPORTANCE OF COMMENTING

Comments inside code are basically human readable descriptions that detail what the code is doing at that particular point. They don't sound especially important but code without comments is one of the many frustrating areas of programming, regardless of whether you're a professional or just starting out.

In short, all code should be commented in such a manner as to effectively describe the purpose of a line, section, or individual elements. You should get in to the habit of commenting as much as possible, by imagining that someone who doesn't know anything about programming can pick up your code and understand what it's going to do simply by reading your comments.

In a professional environment, comments are vital to the success of the code and ultimately, the comment. In an organisation, many programmers work in teams alongside engineers, other developers, hardware analysts and so on. If you're a part of the team that's writing a bespoke piece of software for the company, then your comments help save a lot of time should something go wrong, and another team member has to pick up and follow the trail to pinpoint the issue.

Place yourself in the shoes of someone whose job it is to find out what's wrong with a program. The program has in excess of 800,000 lines of code, spread across several different modules. You can soon appreciate the need for a little help from the original programmers in the form of a good comment.

The best comments are always concise and link the code logically, detailing what happens when the program hits this line or section. You don't need to comment on every line. Something along the lines of: if x == 0 doesn't require you to comment that if x equals zero then do something,

that's going to be obvious to the reader. However; if x equalling zero is something that drastically changes the program for the user, such as, they've run out of lives, then it certainly needs to commented on.

Even if the code is your own, you should write comments as if you were going to publicly share it with others. This way you can return to that code and always understand what it was you did or where it was you went wrong or what worked brilliantly.

Comments are good practice and once you understand how to add a comment where needed, you soon do it as if it's second nature.

![](bbox=[0.05, 0.63, 0.35, 0.93])

```
DEBUG 24h, 70h, 23h, 24h, 19h, 0Ah, 0, 1, 12h, 73h, 71h, 72h, 72h, 75h, 52h
DEFB 60h, 42h, 32h, 42h, 32h, 42h, 32h, 42h, 19h, 22h, 42h, 42h, 32h, 42h, 42h
DEFB 42h, 42h, 32h, 42h, 32h, 42h, 32h, 42h, 32h, 42h, 42h, 42h, 42h, 42h, 42h
DEFB 42h, 32h, 32h, 32h, 42h, 32h, 42h, 32h, 42h, 32h, 42h, 42h, 42h, 42h, 42h
DEFB 42h, 42h, 42h, 42h, 42h, 42h, 42h, 42h, 42h, 42h, 42h, 42h, 42h, 42h, 42h
TITLE DEFB 19h, 0h, 1h, 19h, 19h, 19h, 19h, 19h, 19h, 19h, 19h, 19h, 19h, 19h, 19h
DEFB 50h, 72h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h
DEFB 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h
DEFB 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h
DEFB 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h, 45h, 46h
' Game entry point
;START:
LD A,(RESET).A
LD HL,(STACK).A
LD (SP),A
LD (8000h),A
LD (8041h),A
LD (8040h),A
LD (8042h),A
LD (8043h),A
LD (8044h),A
LD (8045h),A
LD (8046h),A
LD (8047h),A
LD (8048h),A
LD (8049h),A
LD (804Ah),A
LD (804Bh),A
LD (804Ch),A
LD (804Dh),A
LD (804Eh),A
LD (804Fh),A
LD (8050h),A
LD (8051h),A
LD (8052h),A
LD (8053h),A
LD (8054h),A
LD (8055h),A
LD (8056h),A
LD (8057h),A
LD (8058h),A
LD (8059h),A
LD (805Ah),A
LD (805Bh),A
LD (805Ch),A
LD (805Dh),A
LD (805Eh),A
LD (805Fh),A
LD (8060h),A
LD (8061h),A
LD (8062h),A
LD (8063h),A
LD (8064h),A
LD (8065h),A
LD (8066h),A
LD (8067h),A
LD (8068h),A
LD (8069h),A
LD (806Ah),A
LD (806Bh),A
LD (806Ch),A
LD (806Dh),A
LD (806Eh),A
LD (806Fh),A
LD (8070h),A
LD (8071h),A
LD (8072h),A
LD (8073h),A
LD (8074h),A
LD (8075h),A
LD (8076h),A
LD (8077h),A
LD (8078h),A
LD (8079h),A
LD (807Ah),A
LD (807Bh),A
LD (807Ch),A
LD (807Dh),A
LD (807Eh),A
LD (807Fh),A
;Initial lives count
;clear screen image
;fill screen bitmap
; 100h = 500h * 7 + 29
;subroutines for the last room
;(title screen)
;attributes for title screen
;(bottom two-thirds)
BC, 11
BC, 11
84641h
A
E, (C)
;E=0
;E=1
```