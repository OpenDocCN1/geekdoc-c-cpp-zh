
Turvy: Type in blank space "88", OK?
Kate: No, the last two digits at the end.
Turvy: Show me please.
[Kate picks digits.]
Turvy: Two digits before period at end of paragraph?
Kate: Yes.
Turvy: May I continue?
Kate: OK.

[Turvy picks "Smith"]
Kate: No – stop.
Turvy: Show me please.
Kate: I want the last name of the first author.
Turvy: I don't understand – show me please.
Kate: When you have a number of authors, choose the first [picks and copies "Andreae"]. It's before the comma.
Turvy: Word before first comma or colon?
Kate: Yes.

[Turvy picks "S."]
Kate: No.
Turvy: Show me please.
Kate: I want you to take in this case the very first word [picks "Michalski"], then continue as before.
Turvy: You skipped back over words ending in period?
Kate: Yes.
Turvy: Continue?
Kate: OK.

[Turvy picks "Lehn"]
Kate: OK, um, stop [hesitant]. In this case I want you to select the last two words.
Turvy: Show me please.
[Kate picks "van Lehn"]
What's different about this case?
Kate: Hmm [confused],
Turvy: You selected these two words, why?
Kate: Because these two words make up his last name.
Turvy: Is there some feature of that word [highlights "van "] I should look for? That word exactly?
Kate: [hesitant] In this case, yes.

Now Turvy makes a mistake with the date. When Kate typed "88," Turvy found no instance of it in recent actions, so it assumed the number is a constant. Turvy always requires a demo to go with verbal instructions. After Kate shows the right action, it echoes back a new hypothesis.

This next example introduces a new case, multiple authors (see the third entry in Figure 1). Turvy's search pattern was "word before first colon in the paragraph," which selects the last author. Note that Turvy rejects the generalization "any punctuation" for two reasons: words before periods ("E.", "H.") were not given as examples; and Kate said "comma."

A little later on, Turvy comes to an entry in which the surname happens to precede the initials ("Michalski" in Figure 1). Turvy picks the last initial. Kate's hint "first word" does not repair the pattern, so Turvy proposes the pattern "word followed by 0 or more words ending period, followed by comma or colon".

Finally, Kate teaches Turvy to parse names with baronial prefixes ("van Lehn" in Figure 1). Turvy recognizes "case, select last two words" in Kate's hint. "Case" suggests a new special case, or the case of the word. The latter explains "van Lehn," but the Wizard plays dumb. Turvy asks for some feature that completes the pattern: (0 or 1 of ??) followed by word before (0 or more words ending in period) before first comma or colon.

In the dialog presented above, Kate’s goal is to get Turvy to do the task (until a new case requires further teaching), and Turvy’s goal is to get more specific information from Kate about what patterns to look for. Typically, Kate does one example, then Turvy does the next. When Turvy errs, Kate demonstrates the correction and maybe gives a hint; Turvy echoes back its interpretation. If Kate’s hint is ambiguous, Turvy proposes a guess to elicit further explanation. This sample session also illustrates the role of the Wizard, who has to interpret Kate’s actions and hints according to pre-defined rules, while using his discretion to make Turvy a little extra stupid if that helps gather more experimental data.

## An Interface Idea

Turvy extends the notion of programming by demonstration. It watches demonstrations, but also invites the user to point at relevant objects and give verbal hints. Turvy also adopts a more rigorous and general purpose learning method than previous systems, using domain knowledge to learn from one example, but finding similarities and differences over multiple examples and matching the user’s hints with observed features to zero in on a generalization. It can learn concepts that include disjunctions and negations. Although we did not work out all the details of the learning system before testing Turvy, most of its components had already appeared in the machine learning literature, so we were confident that it could be implemented in the near future.

Turvy’s domain knowledge and language understanding are quite primitive. We tested our simulated Turvy on bibliography editing tasks, but Turvy knows nothing about bibliographies. Users have to teach concepts like “surname” as syntactic patterns like “word before colon before italic text.” Although a real instructive agent might have built-in knowledge about bibliographies, as in Turmaline (Chapter 14), users in real situations will be teaching arbitrary new concepts, so we chose to test Turvy’s ability to learn from scratch. Turvy’s background knowledge, a collection of pattern matchers and generalization hierarchies for syntactic features, appears feasible to implement.

Turvy spots keywords and phrases in users’ continuous speech. If the user says, “I want you to find surnames that come before a colon,” Turvy spots only “find, before, colon.” Turvy’s knowledge of English can be implemented as a phrase thesaurus. Spotting phrases in continuous speech is problematic, although Apple Computer’s “Casper” project shows promise in this direction.

## An Experiment

Experience with a previous system, Metamouse (Chapter 7) helped shape the ideas behind Turvy. But it seemed infeasible to extend Metamouse to try out these new ideas, because the system was too big and full of bugs. Moreover, we did not have a complete design for the learning system, nor could we implement speech recognition. These are reasons enough for testing a simulated Turvy. But we had one more reason: we didn't want to predetermine the interaction, we just wanted to put some realistic limits on it.

Testing a simulated rather than a working prototype affords several advantages. First, the simulated prototype is very cheap to implement and easy to change. Second, various implementation details may be left out, with a canned script replacing computation. Third, a reliable, interesting commercial application can serve as the task environment. Fourth (and perhaps most importantly), the designer, in portraying Turvy, becomes directly engaged with the problems that users face, and is therefore more likely to understand them.

In the experiment, we invited a variety of people to teach Turvy six bibliographic editing tasks, ranging from trivial (replace underlining with italics) to taxing (put all authors' given names after their surnames). Users were allowed to invent their own teaching methods and spoken commands, but Turvy had pre-defined limits on inferences it could make and vocabulary it would recognize. We wanted to see how people adapt to an agent that seems to learn like a human being yet has surprising limitations. Also, we wanted to find any regularity in the kinds of instructions people tend to give.

We found that users readily learned to speak Turvy's language and did not object to using it. Turvy's speech output was the most important factor in training them. All users employed much the same commands and used similar wording. Users formed two camps: talkative ones, who focused on interacting with Turvy, and quiet ones, who concentrated on their work. All users came to understand that Turvy learns incrementally, refining a concept as new cases arise. Thus they were content to give one or two demonstrations and let Turvy take over. Few subjects used pointing gestures to focus attention: when Turvy asked them to point at features they became confused. When it asked them to describe features they often did. But the best elicitation technique was to propose a guess: users almost always replied with the correct feature, even though they had no menu from which to choose and Turvy had not mentioned it.

The first stage in preparing for the experiment was to define Turvy's learning mechanism in as much detail as possible. The reason for doing this was to make its behavior consistent and interesting (i.e. plausible). Since the Wizard of Oz could not simulate all of Turvy's inferences on the fly, we used the model to analyze tasks and then script responses to examples (given in a standard order), and also to certain verbal hints.

When defining the model, we assumed that the sort of agent we could implement will have about as much background knowledge and only slightly better inference mechanisms than existing demonstrational interfaces like Peridot, Metamouse, TELS and Eager (see Chapters 6 through 9). The learning mechanisms we envisaged use knowledge-guided generalization to form an initial theory from a first example, followed by similarity-based generalization to refine it over multiple examples (for definitions of these machine learning terms, see the Glossary at the end of this book). Verbal and pointing hints would be used to focus the system's attention on features and objects, causing it to propose them in preference to others when forming generalizations, and possibly causing it to "shift bias" — that is, to consider a different set of features.

## What Turvy learns

Turvy learns “Find&Do” procedures (cf. Triggers, Chapter 17) that consist of:

- syntactic patterns, including constants and variables
- macros, sequences of application events
- conditional subtasks, rules that test search patterns and execute macros
- sequences of one or more conditional subtasks
- loops, repeating sequences

Turvy has two kinds of built-in background knowledge: an algorithm for constructing procedures; and application-specific knowledge about generalizing search and replace patterns. Turvy learns by matching observed features of examples with descriptions already in either its background knowledge or the model of the task it is learning. When generalizing, it matches multiple examples to background knowledge patterns that cover them. Hints help it choose among alternative patterns or try a pattern not directly suggested by examples. We worked through each of the six tasks, manually applying Turvy’s knowledge to build a model. The model of Task 3 (taught by Kate above) is given below.
