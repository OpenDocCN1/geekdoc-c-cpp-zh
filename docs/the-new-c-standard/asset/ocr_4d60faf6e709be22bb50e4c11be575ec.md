# 277



> However, these quantities are only guidelines and do not determine conformance.

This wording appears in an informative annex, which itself has no formal status.

# Other Languages

Many language definitions specify some minimum value for some constructs that implementations are required to support. The Modula-2 Standard contains what it called limit-specification generators. These are a set of Modula-2 programs, which when executed generate a set of Modula-2 programs that an implementation must be capable of translating and executing.

# Common Implementations

Some implementations provide a translator option that allows the developer to control the amount of storage allocated to various internal data structures; for instance, the option -xs1234 might specify a symbol table capable of holding 1,234 symbols. For large programs it can take several attempts before the various options are tuned (enabling the source to be translated within the available storage). Such implementation options may still be provided today, as part of a backwards compatibility mode.

# Coding Guidelines

Most of the limit values are sufficiently generous that few of them are likely to be exceeded. But within these coding guidelines, we are not just interested in translator limitations, we are also interested in developer limitations. There may be readability, comprehensibility, or complexity issues associated with multiple occurrences of some constructs. A program that contains an excessive number of any particular construct could be poorly structured or simply a large program.

In the case of nested constructs, it is often claimed that developers have problems remembering the information if the nesting is too deep. The fact that developers experience problems remembering information on nested constructs suggests they are using short-term memory to hold this information. The capacity limits of short-term memory are only one of the issues involved in comprehending nested constructs. How developers organize information presented to them (from the source code), knowledge held in their long-term memories (about how a program works or memories of previous code readings), and the extent to which information from different nesting levels is related all need to be considered.

It is also important to consider the bigger picture of particular nested constructs. Are the alternatives any better? Some coding guideline documents specify a value for the maximum nesting level of particular constructs[357, 958] (sometimes giving a rationale based on the famous 7±2 paper). These coding guidelines resist the attractions of providing a single, easy-to-calculate, maximum nesting limit. The issues are discussed in more detail within each nested construct.

# 127 nesting levels of blocks

# Commentary

Blocks are created by a number of different kinds of statements. The one most commonly thought of is a compound statement. There is no dependency on the kinds of statement that cause a block to be created. There could be any combination of if/while/for/switch or simply a compound statement with no associated header.

This limit might be reached in automatically generated code, but it would be considered an extreme case.

# C90

> 15 nesting levels of compound statements, iteration control structures, and selection control structures

The number of constructs that could create a block increased between C90 and C99, including selection statements and their associated subststatements, and iteration statements and their associated bodies. Although use of these constructs doubles the number of blocks created in C99, the limit on the nesting of blocks has increased by a factor of four. So, the conformance status of a program will not be adversely affected.