Perhaps the most important aspect of the experience was the “training” the designer received in the guise of Turvy. Being personally responsible for a test user’s discomfort and confusion motivates thoughtfully redesign!

The key risk in using the “Wizard of Oz” method to prototype a system as complex as an instructible interface is that the Wizard will apply more intelligence than he or she is aware of, and thereby obtain inappropriate, optimistic results. We tried to avoid this by analyzing tasks with fairly detailed formal models beforehand. Nonetheless, it remains to be seen whether a fully functional Turvy can be implemented. Handling verbal input and output are likely to be the most difficult problems, and the first implementations will be more primitive than the simulation in this respect. But the ability to learn from multiple examples and focus attention according to user hints should be sufficient to make Turvy an effective instructible interface.

# Acknowledgments

Apple Computer Inc. and the Natural Sciences and Engineering Research Council of Canada funded this research. Richard Mander and Shiftei Karimi of Apple Computer helped design the experiment. Richard Mander and Saul Greenberg (at the University of Calgary) acted as facilitators. We owe a debt of gratitude to the people who tested Turvy.

# Appendix: Formal Models

Grammars for Turvy procedures and text patterns are given below. Notational conventions are as follows: curly braces “{ }” indicate an optional item, star “*” means multiple occurrences, and items in lowercase or enclosed in single quotes are text constants. Thus, ‘|’ means that a curly brace is a literal constant in the text. Type specifiers are enclosed in dots: for instance, “•Pattern•Name” means the name of a Pattern, as opposed to the name of a Task or Variable, etc.

# Procedures

```
Task ::= task Name: {when Context} run Sequence
Context ::= [UserCommand | UserAction | SystemEvent | PatternFound | PatternUpdate]*
Sequence ::= [Loop | Conditional]*
Loop ::= loop Name: repeat ( Sequence )
{LoopCount times | until Context}
```