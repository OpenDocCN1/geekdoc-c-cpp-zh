lated to metadata, may be included to enrich the description. A pattern is usually referred to by its name. In this chapter, the name of a pattern is presented in uppercase in order to distinguish it from the surrounding text.

A collection of patterns, if related, have special implications towards development. A set of related patterns is commonly referred to as a pattern catalog, a pattern system, or a pattern language (Buschmann, Henney, & Schmidt, 2007b), depending on the nature of relationships among patterns. In the following, the aforementioned distinctions between sets of patterns are suppressed unless otherwise stated.

It is not automatic that every solution to a given problem is 'good.' An anti-pattern suggests a 'negative' solution to a given problem. It usually occurs when the context of the problem is not understood or the underlying forces are not optimally balanced. In it original appearance, an anti-pattern was termed as a misfit (Alexander, 1964); in recent years, it has been termed as a dysfunctional pattern (Buschmann, Henney, & Schmidt, 2007b).

# Patterns and Quality

The relationship between a pattern and quality has been known since the notion of a pattern was first introduced. It was then suggested (Alexander, 1979) that the use of a pattern during urban architecture and design leads to 'Quality Without a Name' (QWAN) or 'wholeness' (among a number of other synonyms) in the construction of living spaces.

The interest in this chapter is in the product quality, the product being the Web Application. If used justifiably, a pattern can also aid in the development of high-quality software systems in general and Web Applications in particular. This can be explained as follows. For a given problem (that is, functional requirement of a Web Application) in some stated context, there is usually more than one solution (that is, design). The selection of

a specific solution is based on the resolution of a subset of a number of forces that have the highest priority as determined by the context. These forces can be viewed as non-functional requirements, including quality requirements of the Web Application. If the realization (implementation) of the design is carried out appropriately, then the Web Application can attain the quality attributes with high-priority. However, as discussed in detail in later sections, this is neither trivial nor automatic since, in general, the relationship between quality and patterns is equivocal.

# Related Work on Pattern-Oriented Development of Web Applications

It is well-known that software systems developed in an ad-hoc, casually, or haphazard manner can lead to a variety of issues, including economic problems (such as budget-overruns), management problems (such as delays), and technical problems (such as unfavorable impact on software quality). Indeed, the macro-architecture of such systems can be succinctly described by the BIG BALL OF MUD pattern.

The need for introducing a systematic process in the development of Web Applications involving patterns has been realized since the late 1990s, initially from the hypermedia engineering community and more recently impetus from information systems engineering and software engineering communities. As a result, a number of efforts have been made that are discussed briefly and chronologically next.

For using the patterns in urban architecture and design (Alexander, Ishikawa, & Silverstein, 1977), a procedure has been outlined. It suggests starting by selecting a pattern that most closely matches the project at hand, and then subsequently selecting related patterns that are hierarchically lower in the pattern language. However, this procedure is simplistic in the sense that it does not taken into consideration challenges involved in selecting a pattern from multiple sets of patterns, intricacies