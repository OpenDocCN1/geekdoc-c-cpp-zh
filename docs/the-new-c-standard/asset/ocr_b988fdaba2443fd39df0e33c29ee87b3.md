# Common Implementations

Snelting[1286] applied concept analysis to conditional inclusion directives to produce a visualization of the structure and properties of possible program build configurations.

# Coding Guidelines

The coding guideline issues that are applicable to the if statement are also applicable to conditional inclusion directives.

Experience suggests that developers do not always use the #elif form in contexts where it could be used. The following are possible reasons for this behavior:

+   - Developers having a mental model of conditionals that does not include this construct (an equivalent construct is not available within an if statement).
+   - Developers treating #if/#endif pairs as conceptually independent of any preprocessing directives they may be nested within.
+   - The result of cut-and-paste operations from other parts of the source.
+   - Portability. One common reason why source code contains many nested conditional directives is to handle the behavior of many different translators and environments that has been ported to. Given that historically some translators have not supported the #elif directive, of necessity the source may have had any use of this directive removed.

At the time of this writing there is insufficient information available to make a cost/benefit decision on a guideline recommendation and none is given here.

The constant-expression in a #if directive is sometimes evaluated by readers of the source. The expression may contain integer constants represented using a variety of different forms (e.g., decimal, hexadecimal, character constant, etc.).

A study by Gonzalez and Kolers[515] investigated how subject’s performance on an arithmetic problem was affected by the notational system used to represent values. Subjects were shown an equation of the form p + q = n and had to respond true/false as quickly as possible (e.g., does 2 + 3 = 6?). The numeric values were presented using either Arabic or Roman digits (e.g., V + 3 = IX, 4 + II = 6, etc.). The results were not consistent with a model that translated the numerals into a single representation system before adding and comparing them. Others[1437] have suggested that the difference in performance can be explained by the time taken to encode the different representations.

Mixed notation can occur in C source. For instance, an expression can contain integer constants represented using decimal, hexadecimal, and octal lexical forms. The results of these studies show that there is a cognitive cost associated with mixing different representations in the same expression. There is no obvious guideline recommendation for trading off this cost against the benefit of using different representations (for different expressions).