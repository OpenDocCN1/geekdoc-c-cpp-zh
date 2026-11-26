![](bbox=[0.246, 0.102, 0.752, 0.292])

Figure 8.3: Multiple layers acting as domain-specific platforms for each other.

that each layer uses abstractions provided by the next lower hierarchy level but never uses abstractions from higher levels. For a description of how the levels of the hierarchy can interact and, thus, form domain-specific platforms for each other, see Section 8.3.2.2.

Each level in a DSL hierarchy is associated with a modeler role which uses the DSL of the level to model the application part of this level. Together, the application parts of all hierarchy levels form the whole scientific simulation application to be implemented. Note that we assign a role to each level and not a person. This implies that a single person can fulfill multiple roles in a DSL hierarchy and one role can be assumed by several persons at once.

By employing an individual DSL for each discipline that is involved in an interdisciplinary scientific software project, we achieve a clear separation of concerns. Additionally, this ensures that all participating scientists (who assume modeler roles) are working only with abstractions that they are already familiar with from their respective domain. Due to the high specificity of a well-designed DSL, the code of an implemented solution that uses this language can be very concise and almost self-documenting. This simplifies writing code that is easy to maintain and to evolve, which allows scientists to implement well-engineered software without extensive software engineering training.

# 8.3.2.2 An Example Hierarchy

To demonstrate what a DSL hierarchy looks like for an actual scientific software project, we depict in Figure 8.4 the DSL hierarchy for the development of the Sprat Marine Ecosystem Model, which is a PDE-based spatially-explicit model for the long-term prediction of fish stocks. For additional information concerning the different DSLs of the hierarchy and the Sprat Marine Ecosystem Model itself, refer to Section 8.4 below and [299, 300].