
![](img/51caaf34f55bf35295cd6b52b928f8ff_127_0.png)

Figure 1. A Star desktop.

Figure 1 shows a typical Star desktop. The icons on the desktop include documents, folders, file drawers (directories on remote file servers), printers, and in-and out-boxes. Every icon has a name. Two icons may have the same name even if their contents differ. In figure 1, a document and a folder have been opened; their contents are shown in the two windows.

Star documents can contain text and graphics, tables (with named columns and numbered rows), and fields, which are named regions in the text that hold data.

Along the top of the desktop is a one-line message area that displays errors and informational messages. To the right of the message area is a small box with three horizontal lines, which indicates that a pop-up menu is available at that spot.

Four keyboard commands can be applied to nearly all Star objects. These universal commands are Move, Copy, Delete, and Properties; they apply to the current selection. To delete some text, one selects the text and presses Delete. To copy a document, the user selects the document and then presses Copy. The mouse cursor changes into a small document icon. The user then sets down the copy by clicking the mouse over the desktop, or over, say, a folder; the latter action inserts the copy into the folder.

Pressing the Properties key brings up a dialog box that displays the properties of the current selection, and allows properties to be changed. For instance, if a paragraph is selected, pressing Properties will display a dialog box that describes the paragraph’s margins, line spacing, and so forth.

This description does not begin to do justice to Star, which was remarkable in the richness of its functionality at its introduction. Even today, its seamless integration is enviable. Users did not think of it as a collection of different applications, but instead as a powerful, multifunctional whole.

## User programming in Star

Star provides a programming language called Cusp (for Customer Programming), so that users can automate the procedures specific to their particular applications. Cusp’s commands cover part, but not all of Star’s functionality; certain tasks that can be done manually in Star cannot be programmed in Cusp. In the following example of typical Cusp, CreditBalance is the name of a field in a document.

```
IF CreditBalance > 0 THEN
MOVE THE Document WHOSE NAME IS “Please Pay” TO
THE Printer WHOSE NAME IS “Gutenberg”;
```

A Cusp program can be put into a Cusp button, which lives in a document, and which executes the program when pressed.

SmallStar is a reimplementation of part of the Star system. It was impractical to modify Star to add programming by demonstration. I therefore built a simplified version of Star using the Smalltalk programming system. Though SmallStar lacks much of Star's functionality, it implements or simulates documents, folders, file drawers, printers, text editing, tables, and fields. SmallStar's windows and property sheets are simplified versions of those in Star.

![](img/51caaf34f55bf35295cd6b52b928f8ff_129_0.png)

Figure 2. A SmallStar desktop.

Figure 3. A program to move a named document out of a folder.

![](img/51caaf34f55bf35295cd6b52b928f8ff_130_0.png)

SmallStar also adds features which Star does not have. Most notably, it has program icons and buttons, which are used to hold programs written by demonstration. Figure 2 shows a typical SmallStar desktop.

## Recording programs

I designed the SmallStar recording mechanism to be low overhead, to make it as easy as possible for a user to record a temporary program to do some repetitive task. To write a program by demonstration in SmallStar, a user asks the system to record his or her actions. The user starts the recording process by opening a program icon or button and pressing the Start Recording command in the resulting window (see Figure 3). The Start Recording command can also be invoked from a pop-up menu available from a closed program icon or button. After starting recording, the user goes through the actions of the task to be recorded. When the task is completed, the user invokes the Stop Recording command.

SmallStar not only records the program, but also displays the resulting transcript in a human-readable form. Figure 3 shows a program window containing a very simple program. If the window is open during program recording, SmallStar adds user actions to the program transcript as they are performed.

The transcript language is English-like and was inspired by Cusp. It imposes little non-natural-language syntax or semantics on the user. Small pictographs stand for icons and other Star objects, such as text selections, components of tables, and the like. The transcript language is meant to be read, not written; the user cannot write a program without invoking the recording mechanism.

SmallStar records only the user actions that cause state changes, and does not record simple selection of Star objects. For instance, when an icon is selected and deleted, SmallStar simply records the Delete action, instead of the selection of the icon and then the Delete. An earlier version of SmallStar did record Select as an action, but Select actions turned out always to be redundant to the operation of the program; they made the transcript longer but no clearer to the reader.

The user can edit the resulting program in simple ways, by recording new steps at any point in the program or by deleting existing steps. Such edits may make the program impossible to execute, but SmallStar does not attempt to ensure that it will be able to run an edited program.

To execute a recorded program, the user presses Run in the program window, or chooses Run from the program icon or button pop-up menu. Single-stepping the program is also possible, using the First Step (start from the beginning) and Step (continue stepping) commands. If the program encounters an error while running, it stops, displays an error message, and indicates which statement caused the error.

## Determining the User's Intentions

A user operates on certain data objects when creating a program by demonstration, but does not necessarily tell the system how or why that data was selected. The user can choose a data object for one of several reasons:

- The object is a constant: the same object should be used every time the program is run.
- The object was created by a previous action (such as a copy) in the program.
- The object is just a placeholder in the program; it is a parameter. Each time the program is run, the user (or a calling program) will supply an object to use.
- The object has been chosen based on some characteristics it has.

It is the last possibility that causes the most trouble in systems that provide programming by demonstration. The user can choose an object, but the system may have no idea why the user made the choice, because the user has not communicated his or her intentions to the system.

This problem is particularly acute when programming by demonstration in a direct manipulation system like Star. In a system with a typescript command language, a user may wish to delete all files ending in ".BAS", and can do so by typing something like "delete *.BAS". However, in a "direct manipulation system, the user may simply select all the files ending in ".BAS" from a list and delete them. Suppose the list consisted of the files A.BAS, LETTER.TXT, and A1.BAS. The user would select A.BAS and A1.BAS, and then delete them. The user never gave an explicit search pattern for which files to delete. The system could make a guess, but the pattern could be "*.BAS", "*.*BAS", or even "A*.*". The system cannot know exactly what the user intended.

The problem can be stated in terms of the *intensional* (choosing by description) and *extensional* (choosing by direct reference) capabilities of the system. In a typescript system, the user is more likely to give intensional specifications (like "*.BAS"), which describe salient characteristics of the desired data objects. In a direct manipulation system, the user specifies most data objects extensionally by pointing at them.

A program that is recorded by demonstration in a direct manipulation system is therefore often incompletely specified. The user has chosen some data, but the computation to make the choice (a search, a pattern match, etc.) has been done in the user's head, and has not been communicated to the system. Yet it seems natural to the user, since it is exactly what the user would do when performing the task manually.

Somehow the user must communicate this missing intensional information to the system. One common method is to use inductive inference techniques. The system examines the user's choices, and tries to draw conclusions about the data the user chose. The user may do several examples, not just one. The system notes the differences and commonalities between the examples, and tries to determine what the user meant (Bauer 79) [Biermann 76b].

Inductive inference can work well, but if the number of possible interpretations is large, the user may have to give many examples. It may even be impossible for the user to make his or her intentions unambiguous just by giving examples. For instance, consider the list of files given in the example above. If the user deleted A.BAS in one example, and A1.BAS in another, the user's intentions would still be ambiguous, since a number of different search patterns could be derived from these two examples.

## Specifying intentions in SmallStar

The example given above illustrates the basic problem with inductive inference. The system can guess what the user means, but it cannot be sure. It cannot read
