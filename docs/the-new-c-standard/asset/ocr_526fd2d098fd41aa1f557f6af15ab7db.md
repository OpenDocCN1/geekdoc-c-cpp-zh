# 14.1.4 The majority of confirming dimensions heuristic

While people may not be able to explicitly state an evaluation function that provides a numerical measure of an attribute, they can often give a yes/no answer to the question: *Is the value of attribute X greater (or less) for alternative A compared to alternative B?* This enables them to determine which alternative has the most (or least) of each attribute. This rule consists of the following steps:

+   1. Select a pair of alternatives.
+   2. Compare each matching attribute in the two alternatives.
+   3. Select the alternative that has the greater number of winning attributes.
+   4. Pair the winning alternative with an uncompared alternative and repeat the compare/select steps.
+   5. Once all alternatives have been compared at least once, the final winning alternative is selected.

In many coding situations there are often only two viable alternatives. Pairwise comparison of their attributes could be relatively easy to perform. For instance, when deciding whether to use a sequence of if statements or a switch statement, possible comparison attributes include efficiency of execution, readability, ease of changeability (adding new cases, deleting, or merging existing ones).

# 14.1.5 The satisficing heuristic

The result of the satisficing heuristic depends on the order in which alternatives are checked and often does not check all alternatives. Such a decision strategy, when described in this way, sounds unusual, but it is simple to perform. This rule consists of the following steps:

+   1. Assign a cutoff, or aspirational, level that must be met by each attribute.
+   2. Perform the following for each alternative:
+       - Check each of its attributes against the cutoff level, rejecting the alternative if the attribute is below the cutoff.
+       - If there are no attributes below the cutoff value, accept this alternative.
+   3. If no alternative is accepted, revise the cutoff levels associated the attributes and repeat the previous step.

An example of the satisficing heuristic might be seen when selecting a library function to return some information to a program. The list of attributes might include the amount of information returned and the format it is returned in (relative to the format it is required to be in). Once a library function meeting the developer's minimum aspirational level has been found, additional effort is not usually invested in finding a better alternative.

# 14.1.6 The lexicographic heuristic

The lexicographic heuristic has a low effort cost, but it might not be very accurate. It can also be intransitive; with X preferred to Y, Y preferred to Z, and Z preferred to X. This rule consists of the following steps:

+   1. Determine the most important attribute of all the alternatives.
+   2. Find the alternative that has the best value for the selected most important attribute.
+   3. If two or more alternatives have the same value, select the next most important attribute and repeat the previous step using the set of alternatives whose attribute values tied.
+   4. The result is the alternative having the best value on the final, most important, attribute selected.