
![](img/51caaf34f55bf35295cd6b52b928f8ff_111_0.png)

![](img/51caaf34f55bf35295cd6b52b928f8ff_111_1.png)

Figure 8. The default comment associated with every Text performer (top) and the edited comment to be associated only with the performer named JumbledWord (bottom).

As a designer creates new productions and new performers, the Rehearsal World becomes more complex. The default descriptive help messages can be changed by the designer by simply editing what appears in the prompter's box and selecting the ACCEPT button. This provides a quick and pleasant method for providing descriptive comments for productions, performers and cues.

![](img/51caaf34f55bf35295cd6b52b928f8ff_111_2.png)

Figure 9. A stage named Jumble1 with a menu plus a cue sheet for its STORE category.

It takes our two designers less time to produce their first jumble game than it takes to read about it. Although they have some ideas about how to make the game more interesting and educationally worthwhile, they decide to store what they have implemented so far. It is the stage itself that must be instructed to do the storing. The stage has its own category menu and one of its categories is STORE. They store their efforts under the name Jumble1 (see Figure 9).

No fixed set of functions provided in a design environment will ever be satisfactory; the designers will always run up against the limits of that set and wish for more capabilities. The fact that stages understand cues suggests one of the mechanisms for extensibility in the Rehearsal World: every stage can be converted into a new performer and every stage can be taught new cues. A designer who needs a new kind of performer can construct one by aggregating existing performers on a stage, teaching that stage some appropriate new cues, and converting the result into a new performer.

There are many circumstances in which the designers may wish to aggregate performers: several performers belong together as a logical and spatial unit; a group of performers are to be used repeatedly within a production or in several different productions; a production is very complex, and creating a new performer allows a factorization of the entire problem into smaller ones.

Figure 10. An improved game named Jumble5, which evolved from Jumble1.

![](img/51caaf34f55bf35295cd6b52b928f8ff_112_0.png)

Bill and Laura's jumble game goes through four revisions until it finally becomes the one shown in Figure 10. This improved game contains four Text performers and a Number performer. The large Text at the bottom is used simply to give feedback to the student. The Text labeled “New Word” has been turned into a button; its button action is to cause a new secret word to be chosen from a List and presented in jumbled form in the top Text performer. This performer has also been turned into a button; its button action is to re-jumble itself. The number of re-jumblings is shown by the Number performer next to it. The Text performer in the center of the stage is to be edited by the student who will type the answer there. Every time that Text is changed, it will cause the answer to be checked against the secret word and suitable feedback to be provided. It does this by means of its change action.

When a performer changes in some fundamental way, as when a Number performer changes its value or a Text performer changes its text, it executes its change action. The default change action of a performer is to do nothing, but the designer can define this action for any performer. Certain other performers have additional possible actions: the Repeater performer has a repeat action, the List performer has a selection action, and the Traveler performer has a move action.

In the Jumbles game Laura and Bill use a List performer to keep a list of secret words. Since they don’t want the user to see the List, they place it in the wings (see Figure 11).

While everything should be visible to the designers, not everything should be visible to the user of the production. Wings can hold performers waiting to appear on stage, data structures like the List of secret words, or temporary variables used in computations.

A very simple game grew and prospered as our designers implemented it, changing in response to their new understanding of what they were doing, and to the needs and interests of users and other designers who experimented with it. It became something real that people wish to play with and from which they can get some increased intuitive understanding of the rules underlying English orthography.

![](img/51caaf34f55bf35295cd6b52b928f8ff_113_0.png)

Figure 11. The wings of the Jumble5 game, showing a List performer in which the current secret word is selected.

## Beneath the Rehearsal World—Through the Trapdoor

The Rehearsal World in some ways may be thought of as a visible Smalltalk. Although our original intention was to remove the need for programming at the Smalltalk level, it is paradoxically true that the Rehearsal World provides an excellent entry point for an incipient Smalltalk programmer. Designers may drop through the trapdoor of the Rehearsal World; beneath they will find all the tools of the Smalltalk-80 programming environment. A Rehearsal World tool found there is called the Performer Workshop. It looks like a simplified Smalltalk browser and provides a mid-level mechanism for creating new primitive performers and defining new cues.

For each kind of performer there is a corresponding Smalltalk class that is a subclass of class Performer. The inheritance mechanism of Smalltalk allows the subclass to inherit the message interface of class Performer. Each production corresponds to a subclass of class Stage. When designers store a production, the Rehearsal World defines a new subclass of class Stage. Interestingly, a stage is so much like a performer that class Stage is actually a subclass of class Performer.

![](img/51caaf34f55bf35295cd6b52b928f8ff_114_0.png)

Figure 12. A stage on which a Debugger performer has been placed temporarily so that the designer may observe the code for each successive action.

When designers create new performers, the Rehearsal World defines a new subclass of Performer and writes the code for the appropriate additional methods that the class will need for layout and for cues. Because the code written by the Rehearsal World is indistinguishable from code written by a programmer, one can inspect it and modify it in either a Performer Workshop or a Smalltalk browser (see Figure 3). There are two important features of Smalltalk that are not present in the Rehearsal World. The first is the ability to create a hierarchy of objects. In Smalltalk, when one constructs a new kind of object—that is, a class—one usually constructs it by defining a subclass of the existing class that is most like the new class. In that way the new class can inherit a great deal of the desired behavior. In the Rehearsal World, there is no concept of class. A designer who wants a new production that is similar to an existing one can modify the existing production and store it under a different name. A major weakness of this method is that modifications made to the first production will not be automatically reflected in the modified one. In contrast, a modification made to a Smalltalk class will be automatically reflected in its subclasses. The second difference between Smalltalk and the Rehearsal World is that in Smalltalk there is a distinction between a class and an instance of that class. The class is the abstraction; an object is always an instance of some class. A class may have any number of instances. Any changes to the class will be immediately reflected in all its instances. In the Rehearsal World, there are no abstractions, thus no classes. Everything is visible. Any performer can serve as a prototype and one gets new performers through copying. What is lost is the ability to have changes made to the original reflected automatically in the copies.

Ordinarily the sooner a program gives evidence that something is wrong, the easier it is for the programmer to diagnose the problem. Designers in the Rehearsal World find that bugs manifest themselves very quickly because nearly all state information is visible and because the flow of control from performer to performer is fairly obvious to the eye. Even so, a situation will occasionally arise in which the designer cannot easily account for some behavior on a stage. It seems appropriate in Programming by Rehearsal that help should come in the form of another performer, the Debugger performer (see Figure 12).

## Debugging

A Debugger, when placed on a stage, intercepts all the actions that performers execute, shows their code, and waits for the designer to tell it to go on. While the actions of the production are thus halted, the designers can investigate the cause of a problem using any of the normal Rehearsal World activities such as opening up cue sheets and sending cues. Additional actions that may be initiated are placed in the Debugger's queue for later execution.

An intuitively pleasing, though incorrect, model for the Rehearsal World would be that each performer goes about its business independently of the others except when it needs another performer to answer a question or do something. Performers would be like people in the real world, capable of independent action but interacting through requests. Animation, you might think, would be easy because each performer would have its own rules for moving around on the screen. In this model, which we call the one-process-per-performer model, each performer would essentially have its own processor for its private use. Trouble comes when performers have to share resources and coordinate that sharing. Several schemes for dealing with these problems have been developed over the years.

## Animation and Multiple Processes
