# Semantic Import Based on Everyday English

Chapter 19: Importing and Exporting Data introduced **SemanticImport**, which correlates imported data with the data in the Wolfram Knowledgebase. Once a correlation is made, properties related to the identified object can be looked up and used in computations.

A related command, **SemanticInterpretation**, can be applied to user-given input. Rather than taking an entire file and trying to relate its elements to canonical entities in the Wolfram Knowledgebase, **SemanticInterpretation** takes a string and tries to find knowledge about that single entity. For example, the **SemanticInterpretation** command can be used to identify that "Arizona" corresponds to the US state, and then the Suggestions Bar can provide instant access to bits of information related to Arizona.

```
SemanticInterpretation["arizona"]
```

![](bbox=[0.18, 0.41, 0.77, 0.715])

One advantage to **SemanticInterpretation** is that a single **Entity** is returned as the output, rather than a large collection of pods. This might save you time by eliminating the need to extract a single desired pod from output returned by the **WolframAlpha** command.