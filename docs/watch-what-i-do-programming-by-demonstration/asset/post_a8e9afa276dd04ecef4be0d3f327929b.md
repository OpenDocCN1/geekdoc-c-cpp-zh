
## Employ an abstract editing model

Users can accomplish a given editing task in many different ways, and this confounds procedural models of their performance. For example, moving down to the end of the second line of the next paragraph may involve several mouse-clicks while the user makes up her mind as to the final target, or may be done with innumerable different combinations of basic move commands. Consequently we base programming by demonstration on an abstract editing model that provides a small set of simple operations. For instance, it includes a single select operation that subsumes all sequences of clicks and moves. Many editing actions—such as search-and-replace—are in effect canned procedures and may not need to be provided in an effective programming by demonstration environment.

Our editing model supports the notion of current text position, which may be either a location or a piece of selected text, along with the following operations:

- insert places text at the current position, replacing selected text if any;
- locate allows the user to specify the current location;
- select allows the user to specify a piece of text as the current position;
- delete deletes the currently-selected text.

In practice, users might accomplish any of these operations by a sequence of lower-level ones. For example, a position may be located using several next-line and next-character commands; text may be selected by mark and copy-region commands. Such sequences are mapped into single operations before any generalization occurs. The above four operations constitute a rudimentary editor whose usefulness would be greatly enhanced by additional actions. Many commands could be accommodated within the programming by demonstration scheme without affecting its design, for example:

- search finds a specified text pattern and selects it;
- cut deletes the currently-selected text and saves it in a buffer;
- paste inserts the contents of the buffer at the current position.

## Record a rich context for each editing action

Editing traces are recorded as sequences of actions and attributes. The four operations above—insert, locate, select, delete—correspond to four types of action which are the primitives of the learning system. Insert and select have a parameter that records the text string involved.

To recover the information lost by ignoring the details of individual *move* commands it is necessary to infer what information determines the target of a *locate* action. Because the user might have in mind any of several different location procedures (e.g. skipping a constant number of words or lines, locating the beginning of a word or paragraph, finding a certain left or right context), it is worth recording as much relevant information as possible. With each action, attributes are recorded that characterize the place at which it occurs. The attributes rely on a lexical decomposition of the text into units such as characters, words, lines and paragraphs. Of course, different applications may call for different lexical categories—we are not promoting our particular choice of attributes but rather the methods of generalization that are based on them.

Three basic kinds of attributes are used. The first characterizes the local context of the current position by specifying the preceding and following words. The second gives positional information relative to enclosing units of text, such as beginning, middle, or end of a file, paragraph, or line: we call these “lexical” attributes. Lexical attributes provide less local, and much less detailed, information than the local context. The third measures relative distance from the previous position, and can be expressed in units such as characters, words, lines, and paragraphs.

## Learn from a single example

This technique is designed for editing semi-structured databases that comprise clearly-defined blocks of text. The user demonstrates the procedure on the first block and informs the system when it is complete. Predictions are not made while this first block is being edited because they would likely be unreliable. On the other hand, the user is not given the opportunity to demonstrate the procedure on several blocks because this would invite free variation in task execution, which exacerbates the difficulty of learning.

## Extend the program when errors occur

In actual repetitive editing tasks, subsequent blocks of text often diverge from the format of the first—the database does not exhibit a completely rigid, repetitive, structure. To accommodate this the user must be able to extend the procedure on the fly to account for new circumstances. This is a kind of on-line debugging of programs taught by demonstration.

## Let users practice

We observed that users perform repetitive editing tasks by trial and error in the beginning, and settle on a suitable editing procedure only after some experimentation. It is valuable to provide a practice mode to allow a suitable procedure to be discovered. This can simply take the form of a command that resets the first block of text to its original state, to be invoked after each practice attempt.

In TELS, programming by demonstration takes place in three stages: recording a trace, generalizing it into a program, and executing and extending it. Following a brief practice session in which they settle on an editing strategy for the task at hand, users perform normal editing operations on the first block of text. These are silently recorded. Once the first block is finished, the user signals the system to enter the second stage, creating an initial program based on the trace that has been recorded. The system then begins to execute the program on the next block of text, generating predictions which the user may accept or reject. When a prediction is rejected the user must indicate the correct action, and the program is automatically extended to accommodate it.

## Creating programs

Creating programs involves generalizing a trace—which is in effect a straight-line program—into a procedure that includes variables and control structures such as loops and branches. The idea is to identify steps that are to be merged into a single procedure step, and generalize their attributes. This is a process of induction, and it is inevitable that any proposed solution will have shortcomings in particular situations. Fortunately, the interactive nature of the editing environment gives the user an opportunity to correct for deficiencies in induction.

### Identifying steps to merge

Different steps of the trace are merged in order to form loops and increase the predictability of the action sequence. In general terms, the aim is to find the smallest procedure that accounts for the trace. However, there is a trade-off between the procedure's size and the accuracy with which it “accounts for” the trace. This trade-off can be expressed in terms of the entropy of the predictions [Witten 91], and the best procedure is one that optimizes the entropy. Unfortunately, to find it involves enumerating all procedures that account for the trace, and there is a huge number of these [Gaines 76].

Practical systems do not attempt to enumerate and evaluate all procedures. Instead they form “context” models that merge similar steps when they occur in sufficiently similar contexts [Witten 86]. Translated into the editing domain, these produce the rules of thumb:

- only merge steps that involve the same action;
- when deciding whether to merge two steps, take their neighbors into account.

We also restrict merging to eliminate overlapping loops but permit nested ones by adding the rule:

- do not merge steps if this creates a branch into an already-formed loop.

The first rule results from the fact that the procedure formed must be executable in order to provide any advantage to the user—underspecified actions such as insert-or-select will not help. However, actions with different parameters can be merged. For example, two select actions with different character strings—like “284-4983” and “229-4567” on the first two lines of Figure 1—can be merged by finding a regular expression that covers them both, as described below. Also, insert actions that specify different text may be merged: although this will not produce an executable program step it may reflect unpredictability that is inherent in the task.

Just because the steps involve the same actions does not necessarily mean that they play the same role in the procedure. Merging steps indiscriminately, even though they match, can reduce predictability by losing the correct context within the procedure. The second rule highlights the importance of context, but does not provide a rationale for deciding how much context to use. Our present implementation does not take context into account, but allows the user to correct errors caused by overgeneralization.

### Generalizing attributes and parameters

Associated with *locate* actions are attributes that must be combined when steps are merged, as must the parameters of *select* actions. Many methods of generalizing data types have been identified in the machine learning literature. We need ways of generalizing lexical attributes (beginning, middle, or end of textual unit), numeric attributes (relative distances), and character strings (local contexts).
