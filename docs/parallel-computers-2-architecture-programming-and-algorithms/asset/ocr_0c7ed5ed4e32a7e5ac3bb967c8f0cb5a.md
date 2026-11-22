processor, the product of the two to some extent determining the power of the overall system;

+   (b) the complexity of the switching networks, which will determine the flexibility of the system and hence whether the power obtained by replication can be utilised by a large class of problems;

+   (c) the distribution of the control to the system, i.e. whether the whole array is controlled by a central control processor, or whether each processor has its own controller; and

+   (d) the form of the controller to the system, which may be derived from the flow of control through a predefined instruction sequence or a control structure more suited to declarative programming styles, such as data flow or reduction.

It should be noted that in this model the processors may not have a simple atomic structure, but may themselves contain replication or concurrency, as in the case of the replicated pipeline structures referred to above.

# 3.2.2 The control organisation

Of all the issues raised above, it is perhaps control which provides the major differences between parallel architectures. This is certainly true when considering the overall form of the control (i.e. control flow, reduction, data flow etc) and much controversy surrounds the choice of control for the next generation of computers, the fifth generation (Uchida 1983).

Both data flow (Dennis 1980, Chamber et al 1984) and reduction control strategies (Turner 1982, Chamber et al 1984) can be instrumental in relieving the programmer of the task of explicitly sequencing instructions. This has a profound effect on software engineering (see Chapter 4), as well as providing a framework for a machine execution strategy. In these functional and logical languages instruction sequencing arises from the decomposition of a description of the problem, rather than from an algorithm.

# (i) Data flow

In data flow, an instruction does not execute under the influence of a program counter, but instead is able to execute if and only if all of its operands are available. A dataflow program can therefore be considered as a directed graph, along which data tokens flow, with the output from an operation being connected with an arc of the graph to the operations that consume its result. Instructions in a physical machine would generally be represented as packets containing operations, operands (as data or references) and tag fields giving meaning to this data. The latter is required because the state of the machine can no longer provide a context from which the interpretation of