Stephen Kleene laid the foundations of recursive function theory, a branch of mathematical logic that has had a major influence on computer science. The Kleene star (the asterisk that denotes “zero or more” in diagrams like Figure 17.5) is named after him.

The Kleene star is well known among mathematicians and computer scientists. What is considerably less well known is that Kleene pronounced his last name as if it were written “Clay knee” (with the accent on the first syllable), and not “Clean knee.”

Now consider the line connecting Wheels Class to Car Class. The 4..5 at the “part” end together with the 1 at the “whole” end denotes that each car has from four to five wheels (the fifth wheel is the spare). Because instances of classes come in whole numbers only, this means that the UML diagram models the statement that a car has four or five wheels, as required.

In general, the two dots .. denote a range. Consequently, 0..1 means zero or one, which is the UML way of denoting “optional.” That is why there is the 0..1 next to the line connecting Sun Roof Class to Car Class.

Now look at the line connecting Fuzzy Dice Class to Car Class. At the “part” end, the label is *. An asterisk by itself denotes “zero or more.” Accordingly, the * in Figure 17.5 means that a car has zero or more fuzzy dice hanging from the rearview mirror. (If you want to know more about that asterisk, see Just in Case You Wanted to Know Box 17.1.)

Now look at the line connecting Seats Class to Car Class. At the “part” end, the label is 2..*. An asterisk by itself denotes “zero or more”; an asterisk in a range denotes “or more.” Consequently, the 2..* in Figure 17.5 means that a car has two or more seats. Therefore, in UML if the exact multiplicity is known, that number is used. An example is the 1 that appears in eight places in Figure 17.5. If the range is known, the range notation is used, as with the 0..1 or 4..5 in Figure 17.5. And if the number is unspecified, the asterisk is used. If, as the upper limit in a range is unspecified, the range notation is combined with the asterisk notation, as with the 2..* in Figure 17.5. In passing, the multiplicity notation of UML is based on the entity–relationship diagrams of traditional database theory (see Section 12.6).

# 17.2.3 Composition

Another example of aggregation is shown in Figure 17.6, which models the relationship between a chessboard and its squares; every chessboard consists of 64 squares. In fact, this relationship goes further, it is an example of composition, a stronger form of aggregation. As previously stated, association models the part–whole relationship. When there is composition, then, in addition, every part may belong to only one whole, and if the whole is deleted, so are the parts. In the example, if there are a number of different chessboards, each square belongs to only one board, and if a chessboard is thrown away, all 64 squares

![](bbox=[0.05, 0.82, 0.7, 0.95])