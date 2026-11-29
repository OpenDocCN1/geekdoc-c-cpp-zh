and finally, (3) acceptability of the result upon a composition of patterns in some sequence.

If the end result is unsatisfactory, the selection itself and/or the composition may need to be revisited and revised. This is in agreement with the creative and experimental nature of development that aims to seek alternatives and the iterative and incremental nature of the development process that enables it (for example, through prototyping).

# Composition of Patterns and Pattern Sequences

There are certain essentially invariant constraints that come into play in the development of a set of patterns targeted for Web Applications that an aspiring pattern author need to consider before embarking on such an endeavor. It is known that the nature of a non-trivial Web Application can be inherently heterogeneous (Kanthan, 2009a). For example, the knowledge of the Internet and the Web in particular is intrinsic. In addition, there can be different modalities of information that in turn can be made available in different media types in a Web Application. In other words, the knowledge in the development of a Web Application can span multiple domains. Furthermore, the individual phases of a Web Application (including but not limited to those dealing with conceptual modeling, requirements engineering, designing, and testing) themselves are large constitute sub-disciplines of Web Engineering.

Therefore, the development of a single set of patterns that can be used to build any arbitrary Web Application is simply impractical: (1) it would require an extraordinarily large-scale collaboration of experts in a number of domains (that is already difficult as-is) and, even if that is feasible, (2) it would result in a single monolithic set of patterns, the evolution of which would be prohibitive to manage. Indeed, the decision not to label the collection of object-oriented software design patterns (Gamma et al., 1995) as a 'pattern language' is intentional. This in turn suggests that a given single set of patterns is insufficient

for developing non-trivial software systems and necessitates the presence of multiple sets of patterns. The existence of multiple patterns in a pattern language and the existence of multiple pattern languages are analogous to the existence of, for example, multiple use cases in a use case model, multiple (software) requirements in a (software) requirements specification, and so on. This inevitably leads to the need for composing patterns from different sets that are likely authored by different people in different times.

In applying patterns, the issue of composition of patterns is especially critical. There can two possibilities:

+   1. Intra-pattern set composition. In this case, there is a composition from a single set of patterns. In an intra-pattern set composition, the temporal order in which the patterns are to be applied is predetermined (specified a priori) if they belong to a pattern system or a pattern language.

+   2. Inter-pattern set composition. In this case, there is a composition from multiple sets of patterns. In an inter-pattern set composition, the temporal order in which the patterns are to be applied is not predetermined.

A pattern-oriented Web Application may use a specific collection of patterns from a single or multiple sets of patterns and compose them in some order. This order leads to a pattern sequence. The case of pattern sequences in an inter-pattern set composition based on an arbitrary set of patterns (that are not predetermined but selected by the engineer) is especially challenging and intrinsically depends on the expressiveness of the descriptions of patterns (Porter, Coplien, & Winn, 2005; Zduń, 2007).

The instance or concrete realization of the actual pattern sequence followed is a pattern story. (This is similar to the relationship between a use case and a scenario.) The rationale for selecting patterns and the pattern stories need to be docu