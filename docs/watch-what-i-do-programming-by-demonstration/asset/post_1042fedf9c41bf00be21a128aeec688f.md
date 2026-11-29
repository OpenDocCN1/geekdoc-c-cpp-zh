
## Watch What I Do

## Introduction: Bringing Programming to End Users

Allen Cypher

The motivation behind Programming by Demonstration is simple and compelling; if a user knows how to perform a task on the computer, that should be sufficient to create a program to perform the task. It should not be necessary to learn a programming language like C or BASIC. Instead, the user should be able to instruct the computer to “Watch what I do”, and the computer should create the program that corresponds to the user’s actions. This book investigates the various issues that arise in trying to make this idea practical. The first section of the book describes 18 computer implementations of Programming by Demonstration, and the second section discusses the problems and opportunities for Programming by Demonstration (PBD) in more general terms.

The first system for Programming by Demonstration, David C. Smith’s PYGMALION, was written in 1975, but it was not until the more recent emergence of a large population of personal computer “end users” that the approach began to attract widespread attention. In the 1960’s, computer users were either programmers themselves, or they had programmers who wrote programs specifically for them. This meant that users had their own custom applications — programs designed specifically for their task. Large insurance companies had their own custom accounting programs, and large businesses had custom inventory programs.

With the advent of personal computing, this all changed. Now the local dry cleaner uses a personal computer to handle sales with SalesPoint and to prepare advertisements with MacDraw. Parents are using personal computers at home to manage their finances with Quicken, and their children are writing essays in Word. Instead of using a custom application developed by a nearby programmer for a very specific task, people use a generic application developed by a distant, unknown and unreachable programmer to handle tasks similar to theirs.

Contemporary computer users are “end users”, meaning that they are at the end of the process of computer programming, far removed from the programmer. The programs they are using were not written with their particular needs in mind. The programmer who created Quicken doesn’t know that you work at a second job on the weekends, or that you keep a separate checkbook for household expenses. The programmer who created Word doesn’t know that your English teacher requires book titles to be underlined in your bibliographies. As a result, end users must map their activities into the capabilities of the generic applications. It is inevitable that this mapping process will involve tedious steps that could be automated if only the end user were the programmer who had created the application.

Every week or so, I record my latest credit card charges in Dollars and Sense, a home accounting program. Before I can enter any charges, I have to do the following: I select the “Edit Transactions” command from a menu. A dialog asks me for the Funding Account and the date range. I scroll through a list of about 20 accounts to find “MasterCard”. Then I type in the first day of the current month as the “From” date. Had this program been written specifically for me, it would have had a button labeled “Add MasterCard Charges” that would perform all of these steps. But since this is a generic program, intended for thousands of people with varying accounting needs, an “Add MasterCard Charges” button would not make sense. As a result, I am stuck performing a whole sequence of actions instead of just one, because I am using a generic program to perform a specific task.

![](img/51caaf34f55bf35295cd6b52b928f8ff_25_0.png)

Figure 1. The "Preferences" dialog for MacWrite II.

## End User Programming

This leaves personal computer users in an ironic situation. It is a truism that computers are good at performing repetitive activities. So why is it that we are the ones performing all of the repetition, instead of the computer? Solutions are needed which enable end users to create their own custom commands. The various techniques for achieving this goal are generically referred to as "end user programming". Note that these techniques need not be programming per se; rather, they need to achieve effects that can currently only be achieved through programming. The current approaches to end user programming can be lumped into four categories: Preferences, Scripting Languages, Macro Recorders, and Programming by Demonstration.

Preferences (see Figure 1) are pre-defined alternatives supplied by an application designer to accommodate the varying needs of several different types of users. By choosing one of the pre-defined alternatives offered as a preference, a user can get the application to respond in the way that is most appropriate to his or her working style. Preferences are necessarily restricted to situations that the application designer is able to foresee, and they cannot accommodate the highly idiosyncratic needs of individual users. For instance, there will never be a preference option to "send invoices to all California customers on the 1st of each month, and to all other customers on the 15th". Another limitation of preferences is that at some point, with an overabundance of options, any system which offered all conceivable options would end up with option sheets with hundreds of entries, and it would be untenable for users to find and select their desired choices.

Since preferences offer only fixed alternatives, they are not really general enough to be considered a form of programming.

### Scripting Languages

Scripting Languages (see Figure 2) are currently a popular approach to end-user programming. A scripting language is a small, simple programming language whose vocabulary is specifically tailored to the objects and actions of a particular application domain. The hope is that such a language will not be too difficult for end users to learn. Scripting languages are indeed less daunting than the standard general-purpose programming languages. For instance, in the HyperCard application, the scripting language description for the location of the message box is “the location of the message box”, while the corresponding description in Pascal is “GlobalToLocal(messageWindow^.portBits.bounds.topLeft)”.

However, many of the standard programming difficulties remain. To make the box go away, you must use the command Hide the message box. If you write Close the message box, you get the error message “Can’t close that window”. You can write Hide the message box or Hide “the message box”, but not Hide the “message box”. And of course, for all of these commands, you have to know that this object happens to be called the “message box”.

Figure 2. A HyperCard script.

```
on JumpToStack
put the name of this stack into NameOfStack
go to card 1 of stack Home
doMenu “New Button”
set the style of button “New Button” to roundRect
put “on mouseUp” & return into jumpScript
put “go to ” & NameOfStack & return after jumpScript
put “end mouseUp” after jumpScript
set the script of button “New Button” to jumpScript
set the name of button “New Button” to “Go To ” & NameOfStack
choose browse tool
end JumpToStack
```

In summary, the basic failing of scripting is that it is still programming. That is, 1) users have to learn the arcane syntax and vocabulary conventions of the language, and 2) they have to learn the standard computer science concepts of variables, loops and conditionals. For a significant number of contemporary computer users, be they history students, real estate agents, or shop owners, the hurdle of learning a scripting language is simply too high.

### Macro Recorders

Macro Recorders (see Figure 3) provide users with a way to record their actions. These recorders are a basic implementation of “Watch what I do”. The user issues the “Start Recording” command, performs a series of actions, and then issues the “Stop Recording” command. All of the user’s actions are saved as a sequence, and the user can then invoke a “Redo” command to replay the entire sequence. Many spreadsheet programs and telecommunications programs have built-in macro recorders. For example, the spreadsheet user can automate selecting cells A1 through A15 and copying them to cells E20 through E34. And the telecommunications user can automate the sequence of dialing an on-line service, typing in the login name and password, and selecting a particular bulletin board. There are also some system-wide macro recorders. KeyWatch, on IBM PC’s, will detect and automate a repetitive sequence of keystrokes. QuickKeys, on the Macintosh, can automate a sequence of mouse selections, mouse drags, menu selections, and keystrokes. For instance, by recording the action of dragging the icon “November Advertisement” to the icon of a “BackUp” disk, the user can automate the process of making a backup copy of this document.

The main failing of macro recorders is that they are too literal. They replay a sequence of keystrokes and mouse clicks, whereas most repetitive activities are repetitive at a somewhat higher level of abstraction. Rather than selecting cells A1 through A15, the user may actually want to select this month’s employee sales, which may now occupy cells A1 through A16 if a new employee has joined the department. After logging on to an on-line service, the user may want to download all of the new messages related to Bay Area restaurants. But the specific actions required to accomplish this download will vary as the contents of the bulletin board varies from day to day. Finally, as illustrated in Figure 4, when the user records the command Drag from Screen Location (161, 90) to Screen Location (209, 201) to make a backup of the document “May Advertisement”, it may happen that a replay of that precise action instead moves the document “Phone Numbers” into the “Price List” folder, because the windows and icons on the screen are now in different locations.

![](img/51caaf34f55bf35295cd6b52b928f8ff_27_0.png)

Figure 3. A recorded QuickKeys macro to add page numbering to a Word document. The macro consists of a menu selection followed by three mouse clicks. Executing the “Print Preview...” menu command displays a page of the document as it will appear when it is printed. The first Click selects the “Page Number” tool. The second Click places the page number in the desired location on the page. The third Click is on the “Close” button, removing the “Print Preview” display.
