
<NUM> mc m=+ +/-
mc m=+ + +
m+= +/ + <NUM>
+/- + <NUM> =
* <NUM> = exp
. . .
x mr = <NUM>
mr = <NUM> mc
= <NUM> mc m=
<NUM> mc m= +/-
. . .

Figure 7. The mapped model that is constructed from Figure 6

the actual context ".2 mc m=s" has not been seen before. Furthermore, the system was constructed to be more conservative about predicting numbers than operators. No prediction was made unless it would have been correct the previous n times it occurred, and n was set differently for operators (n=1) and numbers (n=2). Thus the tuple "m=+ +/ + 1" is not used to predict the 1 on the second line of Figure 3, but it is used on the third line.

Except for its ability to parse numbers in the symbol string and to distinguish numbers from operators, the system incorporates no knowledge about the calculator or calculation sequences. For example, it will learn nonsense sequences like "1 1 + + 1 1 + + " and regurgitate them just as readily as syntactically meaningful sequences. (The sequence "xx" that occurs in Figure 5 may seem anomalous; in fact it is the calculator's way of squaring a number.) The procedure is entirely lexical and does not recognize patterns of numbers. For example, in the sequence, .1, 2, 3, ... of Figure 3 it is evident what should come next but the system does not spot the pattern. Also, it does not notice multiple occurrences of the same input data. For example, if x exp(1-x) were to be evaluated on a calculator without a memory, x would have to be entered twice. The modeling procedure is incapable of exploiting this redundancy.

A common source of variation in calculator sequences is the discovery of an easier way to do the task. For example, halfway through Figure 5 one may decide to enter 1.81 directly instead of ".9 x x = + 1". This is unlikely in the present example, for no penalty is associated with the latter sequence once it has been learned. However, if the simplifying discovery is made early on in the interaction it may cause some incorrect predictions.

## Conclusion

This system illustrates how systematic processing of a "history list" of previous interactions can be used to predict future entries. Rather than being invoked explicitly, the history list is accessed implicitly to provide assistance to the user.

Despite the fact that the modeler has no knowledge of the syntax or semantics of the dialogue, it is remarkably successful. For example, when the three short repetitive problems of Figure 3-5 were concatenated into a single input sequence, over 75% of the sequence elements were predicted and less than 1.5% of predictions were incorrect. There is always a temptation to adjust system parameters in retrospect to yield good performance, and when this was done, nearly 80% of correct predictions were achieved with an error rate of under 0.5%.

The basic idea behind the predictive calculator has been engineered into a device called the REACTIVE KEYBOARD that accelerates typewritten communication with a computer system by predicting what the user is going to type next [Darragh 92]. Obviously, as with the calculator, predictions are not always correct, but they are correct often enough to form the basis of a useful communication device. Since predictions are created adaptively, based on what the user has already typed in this session or in previous ones, the system conforms to whatever kind of text is being entered. It has proven extremely useful for people with certain kinds of communication disability.

## Acknowledgments

It is a great pleasure to acknowledge the influence and encouragement of Brian Gaines, John Cleary, and especially John Andreea. John Darragh skillfully implemented the predictive calculator program on a PDP-11/40 computer.

## Predictive Calculator

| 特性 | 说明 |
|------|------|
| **Uses and Users** | Application domain: Calculator |
| **User Interaction** | How does the user create, execute and modify programs? User creates programs simply by using the calculator. There is no special learning mode. The only user interaction, beyond doing the task, is to press Undo when the predictor makes a mistake. By rejecting a prediction, the user forces the calculator to learn a new prediction from that context. |
| **Inference** | Inferencing: Keeps a history of all four-token sequences (a token is a number or an operator). Whenever the user types three tokens that match a recorded sequence, the Predictive Calculator predicts the fourth. (Any fixed value can be used instead of "four"). Program constructs: Can ask for user input for any data that varies, but cannot create a variable (e.g. it does not identify the two X's in "X^2 + 5X") |
| **Knowledge** | Types and sources of information: No syntactic rules. (e.g. it will happily learn the sequence "1 1 + 1 1 + +" if that is what the user enters) |
| **Implementation** | Machine, language, size, date: PDP-11/40, 1982. |

## PROGRAMMING BY REHEARSAL

- Stages:
- AnEmptyStage
- BasicTroupe
- ControlTroupe
- DebugTroupe
- GraphicsTroupe
- TimeTroupe
- Calculator
- Converter
- Globs
- GoldRush
- Greetings
- Histogram
- Joy Bunny
- Jumbles
- MoonBunny
- Plotter
- Racetrack
- Thanks

![](img/51caaf34f55bf35295cd6b52b928f8ff_100_0.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_100_1.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_100_2.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_100_3.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_100_4.png)

BasicTroupe
The Basic Troupe contains the three performers that are most frequently needed. The first is a Text performer which is used to show and manipulate strings. It's useful for headings as well as for making soft buttons on the screen that the user can press. There is also a Number performer which can do arithmetic, as a Counter performer which can be formatted with leading zeros and can manipulate bases from 2 to 10.

- STAGES HELP RESHOW CLEAR PRINT QUIT

The entire Rehearsal World theater, showing the STAGES menu at the left, all the available Troupes, and a descriptive help message about the BasicTroupe.

## Rehearsal World: Programming by Rehearsal

William F. Finzer
and
Laura Gould

### Introduction

Programming by Rehearsal is a visual programming environment that non-programmers can use to create educational software. It combines many of the qualities of computer-based design environments with the full power of a programming language. The emphasis in this graphical environment is on programming visually: only things that can be seen can be manipulated. The design and programming process consists of moving "performers" around on "stages" and teaching them how to interact by sending "cues" to one another. The system relies almost completely on interactive graphics and allows designers to react immediately to their emerging products by showing them, at all stages of development, exactly what their potential users will see.

The process is quick, easy, and enjoyable; a simple program may be constructed in less than half an hour. The beginning set of 18 primitive performers, each of which responds to about 70 cues, can be extended as the designers create new composite performers and teach them new cues.

We were motivated to undertake this project by our desire to give programming power to those who understand how people learn; we wanted to eliminate the need for programmers in the design of educational software. Programming by Rehearsal is implemented in the Smalltalk-80 programming environment and runs on a large, fast, personal machine: the Xerox 1132 Scientific Information Processor (the Dorado).

### Computers and Intuition

In the spring of 1980 our attention was focused on a topic we called Computers and Intuition. It seemed to us that newly available, high-resolution computer images, combined with interactive control over these images, constituted a new medium for the presentation of information and concepts.

We were particularly concerned with the implications that this interactive computer graphics medium might have for education. We were also thinking about how paradoxical it was that the computer was often viewed as an engine for improving cognitive and analytical skills, while it might turn out that because of its superlative dynamic graphics, its main new contribution to education might be in the enhancement of non-analytical, intuitive thought.

Such ideas were certainly not new. Even 15 years ago, a few farseeing people proposed that computer graphics would have a profound effect on human learning. As Brown and Lewis wrote in 1968, “In the same way that books support man’s linear and verbal thinking. Machines will support his graphic and intuitive thought processes.” (See [Dean 68].) Similarly, in 1969 Tony Oettinger wrote “Computers are capable of profoundly affecting science by stretching human reason and intuition, much as telescopes or microscopes extend human vision.” (See [Oettinger 69].) It seemed that now we had both the software and hardware to realize these visions.

From these ruminations grew the design and implementation of a system called TRIP which attempted to give students an intuitive understanding of algebra word problems through the manipulation of high-resolution pictures. (See [Gould 82b].) TRIP, implemented in the Smalltalk-76 system (see [Ingalls 78]) on research hardware, a Xerox Alto, took about two months to design and four months to implement. It was structured in the form of a kit so that teachers could add new time-rate-distance problems fairly easily; it included a diagram checker, an animation package, an expression evaluator, and an extensive help system.
