The first stage in preparing for the experiment was to define Turvy's learning mechanism in as much detail as possible. The reason for doing this was to make its behavior consistent and interesting (i.e. plausible). Since the Wizard of Oz could not simulate all of Turvy's inferences on the fly, we used the model to analyze tasks and then script responses to examples (given in a standard order), and also to certain verbal hints.

When defining the model, we assumed that the sort of agent we could implement will have about as much background knowledge and only slightly better inference mechanisms than existing demonstrational interfaces like Peridot, Metamouse, TELS and Eager (see Chapters 6 through 9). The learning mechanisms we envisaged use knowledge-guided generalization to form an initial theory from a first example, followed by similarity-based generalization to refine it over multiple examples (for definitions of these machine learning terms, see the Glossary at the end of this book). Verbal and pointing hints would be used to focus the system's attention on features and objects, causing it to propose them in preference to others when forming generalizations, and possibly causing it to in "shift bias" — that is, to consider a different set of features.

# What Turvy learns

Turvy learns “Find&Do” procedures (cf. Triggers, Chapter 17) that consist of:

+   - syntactic patterns, including constants and variables
+   - macros, sequences of application events
+   - conditional subtasks, rules that test search patterns and execute macros
+   - sequences of one or more conditional subtasks
+   - loops, repeating sequences

Turvy has two kinds of built-in background knowledge: an algorithm for constructing procedures; and application-specific knowledge about generalizing search and replace patterns. Turvy learns by matching observed features of examples with descriptions already in either its background knowledge or the model of the task it is learning. When generalizing, it matches multiple examples to background knowledge patterns that cover them. Hints help it choose among alternative patterns or try a pattern not directly suggested by examples. We worked through each of the six tasks, manually applying Turvy’s knowledge to build a model. The model of Task 3 (taught by Kate above) is given below.