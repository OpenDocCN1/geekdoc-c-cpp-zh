
(Aside: the screen shots in this chapter are from a recent HyperCard simulation of Pygmalion done on a Macintosh computer by Allen Cypher and myself. Therefore the window appearance differs slightly from the actual system.)

The Pygmalion window consists of several parts:

- "menu" area – a menu of icons and operations on icons (a rather mixed bag actually—today the icons would be in a palette and the operations in pull-down menus). The icons are under the "opcodes" and "control" headings, and the operations are under the "icons" and "others" headings. This is the complete icon editor.
- "mouse value" area – Programmers could type a value here, and it would become "attached" to the mouse. It could then be deposited in icons.
- "remembered" area – When the system is "remembering," the last couple of operations performed are displayed here.
- "smalltalk" area – Smalltalk expressions could be typed and evaluated here.
- "mouse" area – Pygmalion was implemented on a computer having a three button mouse; this area displayed the meaning of each button in the different modes.

Except for the menu, these parts are not really important. As I mention at the end, I would get rid of them all were I to reimplement the system today. But with these as our resources, let's define factorial.

The entities with which one programs in Pygmalion are what I call "icons." An icon is a graphic entity that has meaning both as a visual image and as a machine object. Icons control the execution of computer programs, because they have code and data associated with them, as well as their images on the screen. This distinguishes icons from, say, lines and rectangles in a drawing program, which have no such semantics. Pygmalion is the origin of the concept of icons as it now appears in graphical user interfaces on personal computers. After completing my thesis, I joined Xerox's "Star" computer project. The first thing I did was recast the programmer-oriented icons of Pygmalion into office-oriented ones representing documents, folders, file cabinets, mail boxes, telephones, wastebaskets, etc. [Smith 82]. These icons have both data (e.g. document icons contain text) and behavior (e.g. when a document icon is dropped on a folder icon, the folder stores the document in the file system). This idea has subsequently been adopted by the entire personal computer and workstation industry.

To get started, I define an icon for the function:

![](img/51caaf34f55bf35295cd6b52b928f8ff_51_0.png)

I create two sub-icons to hold the argument and value, and then draw some (crude) graphics to indicate the icon's purpose:

![](img/51caaf34f55bf35295cd6b52b928f8ff_51_1.png)

Finally I make the outside border invisible:

![](img/51caaf34f55bf35295cd6b52b928f8ff_51_2.png)

I now select the icon, invoke the “define” operation, and type in the name “factorial.” This associates a name with the icon. The first thing the system does with a newly created function is to capture the screen state. Whenever the function is invoked, it restores the screen to this state. This is so that the function will execute the same way regardless of what is on the screen when it is called. So before invoking “define,” I make sure that I clear off any extraneous icons lying around. Icons may be deliberately left on the screen when function is defined; these act as global variables. When the function is invoked, the “global” icons and their current values are restored to the screen (if they weren’t already present) and are therefore available to the function.

As soon as I invoke the “define” operation, the system enters “remember mode,” causing every action I subsequently do to be recorded in a script attached to the icon. So one defines functions simply by working out examples on the screen. Programs are created as a side effect. Here I’ll arbitrarily work out the value of factorial for the number “6”. (Choosing good examples is an art. One wants both typical values and boundary cases. Even in conventional programming, choosing test cases poorly is a principal sources of bugs. Pygmalion does not solve this problem.)

I type "6" into the argument icon:

![](img/51caaf34f55bf35295cd6b52b928f8ff_52_0.png)

Whenever all the arguments to a function are filled in, the system immediately invokes it. This was an experiment and is not inherent in programming by demonstration, or even necessarily a good idea. Functions in Pygmalion can be invoked even if their code is undefined or incomplete. When the system reaches a part of the function that has not yet been defined, it traps to the user asking what to do next. This was implemented by placing a "trap" operator at the end of every code script. When a trap operator is executed, the system reenters "record mode." Every action subsequently performed is inserted in the code script in front of the trap. When the user invokes the "done" operation indicating that this code script is finished, the system leaves "record mode" and removes the trap operator. Otherwise the trap operator remains there.

Factorial is now ready to execute, so the system invokes it. Since there is no code defined for it yet, it immediately traps to the programmer asking what to do. I move the factorial icon out of the way to make some room on the screen:

## Pygmalion demo

- menu
- icons
- create
- change
- delete
- copy
- refresh
- show
- name
- value
- shape
- body
- opcodes
- +
- -
- *
- /
- =
- <
- >
- and
- or
- not
- control
- ?
- call
- return
- repeat
- done
- eval
- others
- remember
- constant
- define
- display
- draw
- text
- break

![](img/51caaf34f55bf35295cd6b52b928f8ff_53_0.png)

- mouse value
- mouse
- remembered
- smalltalk

From here on, in order to save space in these pictures I won't show the window title or any area that is not directly involved in the actions being described.

I want to test if the argument is equal to 1. Actually, I can see that it isn't; it's 6. So why do I have to make a test? The answer is that Pygmalion is designed for programmers. Programmers know that functions will be called with different arguments, and they try to anticipate and handle those arguments appropriately. This is a little schizophrenic of Pygmalion: on the one hand it attempts to make programming accessible to a wider class of users; on the other, it relies on the kind of planning which only experienced programmers are good at. But anticipation is not inherent in programming by demonstration. Henry Lieberman's Tinker (Lieberman 80, 81, 82) doesn't force users to anticipate future arguments. In Tinker one writes code dealing only with the case at hand. When Tinker detects an argument that is not currently handled, it asks the programmer for a predicate to distinguish the new case from previous ones. The programmer then writes code to handle the new case. Tinker synthesizes a conditional expression from the predicate, the new code, and the existing code. Programmers never have to anticipate; they need only react to the current situation. This is an improvement over Pygmalion's approach.

At any rate, I've decided that I will need a conditional, so I invoke the "?" item in the menu. The system enters a mode waiting for me to specify where to put the conditional icon. When I click the mouse, the icon is placed at the cursor location:

![](img/51caaf34f55bf35295cd6b52b928f8ff_55_0.png)

The conditional icon consists of three sub-icons: one for the predicate and two to hold the code for the true and false branches. The predicate icon is the "argument" to the conditional; as soon as it has a value, the appropriate branch icon executes.

To test if the factorial argument is equal to 1, I click on the “=” menu item, point where I want the icon to go, and the system creates an equality-testing icon:

![](img/51caaf34f55bf35295cd6b52b928f8ff_56_0.png)

It has two sub-icons to hold the data being tested. I drag the “6” down from factorial’s argument icon and deposit it in the left hand sub-icon:

![](img/51caaf34f55bf35295cd6b52b928f8ff_56_1.png)

(During playback—“watching the movie,”—Curry’s system animated such value dragging, making for a quite articulate movie; this was an improvement over Pygmalion, which did no such animation.) Then I type a “1” into the right hand sub-icon:

![](img/51caaf34f55bf35295cd6b52b928f8ff_56_2.png)

The equality icon is now fully instantiated, so it executes. It is defined to replace its contents with the result of the test. Since 6 is not equal to 1, it replaces its contents with the symbol “false”:

![](img/51caaf34f55bf35295cd6b52b928f8ff_56_3.png)
