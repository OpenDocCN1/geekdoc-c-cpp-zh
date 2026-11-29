
## Conclusion

the subtask simultaneously. For example, recording the keyboard macro in figure 3 actually transforms one of the lines, so progress towards completing the overall task is hindered minimally.

This technique has its greatest potential when mixed with history-based techniques. For example, Allen Cypher's Eager (Chapter 9) records the user's actions into an event history. When Eager detects the user doing repetitive actions, it indicates this to the user by highlighting what it expects the user to select next. For certain classes of algorithms, the user can implement an algorithm at almost no risk because the user takes no special actions. The decision of whether to invoke the algorithm still involves some risk because the exact behavior of some algorithms is difficult to predict. Therefore additional techniques such as undo and slow motion execution will have to be extended and refined.

Just-in-time programming requires a new type of programming system because users frequently encounter at least one of the five obstacles when using existing programming systems. With a traditional programming language, users are likely to encounter inaccessible data and operators. With scripting languages, users are likely to encounter the effort of entering the algorithm. With macros, users are likely to encounter limited computational generality. Often these systems introduce multiple obstacles to the user. In particular, risk is almost universally a significant obstacle.

The five obstacles outline multiple avenues of research. The effort of entering algorithms and limited computational generality encourage researching ways to balance PBD with techniques that ensure full Turing-complete computational generality. The effort of invoking the algorithm encourages designing flexible invocation schemes that will not interfere with the existing user interfaces of applications. Inaccessible data and operators encourages establishing new communication protocols or finding ways to take advantage of existing protocols. Risk encourages researching PBD techniques that allow the user to flirt with the possibility of automating a subtask without hindering their progress on the overall task. Researching ways to overcome the obstacles individually gives the freedom to investigate and evaluate these and other more speculative research directions.

When it comes time to produce practical just-in-time programming systems, all of these obstacles must be addressed simultaneously. If compromises need to be made among which of the five obstacles to address, eliminating risk should receive the highest priority. If users cannot accurately assess the risks, the programming system will fail for lack of use. The goal should be to create a programming system where users can know that in the worst case, attempting just-in-time programming will not hinder progress towards completing the task. Then users will be able to confidently use the full extent of the programming system to profit from their algorithmic insights.

PBD promises to play an important part in making effective just-in-time programming a reality. It is the most promising research area for addressing risk and the effort of entering the algorithm. It plays supportive roles with the effort of invoking the algorithm and the inaccessible data and operators. The open question is whether PBD combined appropriately with other techniques can produce a programming system that eliminates all the obstacles.

## Acknowledgments

This research was funded by Apple Computer. I would like to thank Allen Cypher for encouraging a simplified presentation of this work, Ted Kaehler for contributing his HyperCard expertise, and Andy Sears for helpful comments.

## Appendices

## A Programming by Demonstration Chronology: 23 Years of Examples

David Maulsby and Alan Turransky

with contributions from Allen Cypher, Bill Finzer, Henry Lieberman, Brad Myers and Ian Witten

### Introduction

The following chronological timeline presents a historical look at systems, techniques, and ideas which have served as significant milestones in the birth, maturity, and development of the programming by demonstration field throughout the past 23 years. Since programming by demonstration has drawn upon so many disciplines, we have included relevant work from other fields in order to provide an appropriate context in which to view this work. This timeline is an attempt to properly place work which has grown into programming by demonstration, in relation to other fields, revealing the many connections between them. Those systems mentioned in this book are highlighted in **boldface**. Other programming by demonstration systems are *italicized* and related machine learning research is <u>underlined</u>.

### 1970 - 1975

Learning structure descriptions from examples. Patrick Winston's early work on a machine learning concepts from human teachers [Winston 70].

Instant Turtle. Cynthia Solomon creates a “one-finger” LOGO language called TEACH to instruct children about problem solving. A vocabulary of single alpha-numeric commands manipulate a graphical turtle (See [Abelson 80]), where numbers are used to set default values. The system remembers the steps of a procedure [Papert 80].

Button Box. Radia Perlman creates a hardware input device for a robotic turtle to demonstrate and teach children about LOGO programs. The language used with this is known as TORTIS [Smith 75].

Pygmalion. David Canfield Smith creates the first system for programming by demonstration. It introduces icons and mixed initiative computing (the defining of conditional branches on demand) [Smith 75].

### 1976

Autoprogrammer. A system for creating Lisp programs from traces. The user types in several examples in the form of a Lisp script, stating which values are constants or variables; the system matches similar steps. Mismatches are treated as branches and the user explicitly states the conditional test [Biermann 76a].

### 1977

PURR-PUSS. A multiple context learning system which can be trained to respond to events on various streams of input. The system uses feedback of its own outputs into input to remember state [Andrae 77].

Thesys. A system for constructing Lisp programs from examples. Users present a series of transformations of an example and the system generates the code, including recursive calls [Summers 77].

QBE. Query by example. A system for specifying database queries by (possibly fictitious) examples. The user states field names and gives example values, specifying which are constant or variable. Variables are used to link one stage of a query with another [Zloof 77b].

EOM. An environment for writing computer code by creating animated sequences. It contains a two-dimensional way of specifying animation scripts, which eliminates number specifications and typing of initial conditions [Pangaro 77].

### 1978

Programming by abstract demonstration. Programs containing only constants are demonstrated on concrete data; those with variables are demonstrated on icons standing for abstract values. The phrase “programming by demonstration” is coined [Curry 78].

EP. Exemplary programming. A system to automate sequences of commands to programs which use simple keyboard input. It queries the user for names and values of parameters, and substitutes variables for example data. Users demonstrate actions, explicitly stating control flow [Waterman 78].

Scribe. A text formatter. The system has knowledge of many complex document types (reports, etc.) and can automatically structure a document’s text (including hyphenation, footnotes, tables of contents, indexes, and bibliographies) to fit into these structures. The system is also capable of producing documents formatted for different output devices [Reid 85].

### 1979

VisiCalc. The first commercially available spreadsheet program [Frankston 80].

ID3. A polynomial algorithm for inducing DNF (Disjunctive Normal Form) concepts from examples [Quinlan 86].

Model Inference System. A theoretical framework for program debugging with a practical implementation of an interactive debugger. Contains diagnosis algorithms that can isolate an erroneous procedure given a program and an input on which it behaves incorrectly. The algorithms are interactive and can query the programmer for the correctness of intermediate results of procedure calls. It uses these queries to diagnose the error [Shapiro 86].

Tinker. A system capable of evaluating user written Lisp code fragments on the fly (See [Brown 81]). It merges multiple examples into conditional structures, asking the user to state tests and distinctions between cases [Lieberman 80].

EMACS. A text editor with programming language and macro recorder built into it [Stallman 87].

Programming by example with inferencing based on application knowledge. The system classifies example values as constants, variables, or inputs according to the operational context in which they occur [Bauer 79].

### 1981

### 1980

ThingLab. A system containing graphical and demonstrational techniques for programming constraint networks [Boring 81].

Tom Mitchell introduces the notion of “bias” in learning systems as necessary for forming generalizations [Mitchell 80].

Build. Dynamic program building. A user writes code fragments which the system evaluates on the fly (See Tinker [Lieberman 81]) while keeping track of “loose ends” such as empty branches or loops. The user is able to edit any part of the program at any time [Brown 81].
