Problem, and Solution sections, which summarize a pattern's essence. The Solution section foreshadows the Structure and Dynamics section, which then present detailed information about how a pattern works, preparing readers for the Implementation section.

The Example Resolved, Variants, Known Uses, Consequences and See Also sections complete each pattern description. We include extensive cross-references to help you understand the relationships between the patterns in this book and other published patterns.

To anchor the presentation of a pattern's implementation activities to production software systems, much of the sample code is influenced by components provided in the ACE framework [Sch97]. If you first want to get an overview of all the patterns you may therefore want to skip over the Implementation sections on your initial pass through the book and come back to them when you need to know a particular pattern's implementation details.

Although the pattern form we use in this book incurs some repetition within the pattern descriptions, we have found that this repetition helps readers navigate through the descriptions more effectively by minimizing 'back-tracking'.

In the diagrams that explain the structure and behavior of our patterns we tried to follow standard UML whenever possible. In few cases, however, UML did not allow us to express ourselves precisely enough. Thus we 'extended' the standard notation slightly, as specified in the Notations chapter.

# Background Reading

Many patterns, particularly Reactor (179), Proactor (215), Half-Sync/Half-Async (423), and Leader/Followers (447), assume you are familiar with the following topics:

+   * Object-oriented design techniques, such as patterns [GoF95] [POSA] and idioms [Cope92], UML notation [BRJ98], and the principles of structured programming, specifically encapsulation and modularity [Mey97].