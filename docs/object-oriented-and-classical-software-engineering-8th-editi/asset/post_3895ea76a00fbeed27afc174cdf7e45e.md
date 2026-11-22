
## FIGURE 14.6 (continued)

| Module name | count_number_of_words |
| Module type | Function |
| Return type | integer |
| Input arguments | validated_file_name : string |
| Output arguments | None |
| Error messages | None |
| Files accessed | None |
| Files changed | None |
| Modules called | None |
| Narrative | This module determines whether validated_file_name is a text file, that is, divided into lines of characters. If so, the module returns the number of words in the text file; otherwise, the module returns -1. |

| Module name | produce_output |
| Module type | Function |
| Return type | void |
| Input arguments | word_count : integer |
| Output arguments | None |
| Error messages | None |
| Files accessed | None |
| Files changed | None |
| Modules called | format_word_count arguments: word_count : integer formatted_word_count : string display_word_count arguments: formatted_word_count : string |
| Narrative | This module takes the integer word_count passed to it by the calling module and calls format_word_count to have that integer formatted according to the specifications. Then it calls display_word_count to have the line printed. |

The design of Figure 14.6 is independent of the programming language. However, if management decides on an implementation language before the detailed design is started, the use of a program description language (PDL) for representing the detailed design is an attractive alternative (pseudocode is an earlier name for PDL). PDL essentially consists of comments connected by the control statements of the chosen implementation language. Figure 14.7 shows a

## FIGURE 14.7 PDL (pseudocode) representation of the detailed design of four methods of four example.

```cpp
void perform_word_count ()
{
    String     validated_file_name;
    int        word_count;
    if (get_input (validated_file_name) is null)
        print "error 1: file does not exist";
    else
    {
        set word_count equal to count_number_of_words (validated_file_name);
        if (word count is equal to -1)
            print "error 2: file is not a text file";
        else
            produce_output (word_count);
    }
}

String get_input ()
{
    String     file_name;
    file_name = read_file_name ();
    if (validate_file_name (file_name) is true)
    {
        return file_name;
    }
    else
        return null;
}

void display_word_count (String formatted_word_count)
{
    print formatted_word_count, left justified;
}

String format_word_count (int word_count) {
    return "File contains" word_count "words";
}
```

detailed design for the remaining four modules of the product written in a PDL with the flavor of C++ or Java. A PDL has the advantage that it generally is clear and concise, and the implementation step usually consists merely of translating the comments into the relevant programming language. The weakness is that sometimes there is a tendency for the designers to go into too much detail and produce a complete code implementation of a module rather than a PDL detailed design.

After it has been fully documented and successfully tested, the detailed design is handed over to the implementation team for coding. The product then proceeds through the remaining phases of the classical software life cycle.

## How to Perform Data Flow Analysis Box 14.1

- Iterate
  - Find the point of highest abstraction of input of each input stream.
  - Find the point of highest abstraction of output of each output stream.
  - Decompose the data flow diagram using these points of highest abstraction.
- Until the resulting modules have high cohesion.
- If a resulting coupling is too high, adjust the design.

FIGURE 14.8
The data flow diagram with multiple input and output streams.

![](img/9419ba816871e73387125a555808e12e_493_0.png)

### 14.3.2 Data Flow Analysis Extensions

The reader may well feel that this mini case study is somewhat artificial, in that the data flow diagram (Figure 14.3) has only one input stream and one output stream. To see what happens in more complex situations, consider Figure 14.8. Now there are four input streams and five output streams, a situation that corresponds more closely to reality.

When there are multiple input and output streams, the way to proceed is to find the point of highest abstraction of input for each input stream and the point of highest abstraction of output for each output stream. Use these points to decompose the given data flow diagram into modules with fewer input-output streams than the original. Continue this way until each resulting module has high cohesion. Finally, determine the coupling between each pair of modules and make any necessary adjustments.

Data flow analysis is summarized in How to Perform Box 14.1.

## 14.4 Transaction Analysis

A transaction is an operation from the viewpoint of the user of the product, such as “process a request” or “print a list of today’s orders.” Data flow analysis is inappropriate for the transaction-processing type of product, in which a number of related operations, similar in outline but differing in detail, must be performed. A typical example is the software controlling

## How to Perform Transaction Analysis

- Design the architecture in terms of two components:
  - The analyzer.
  - The dispatcher.
- For each set of related operations
  - Design one basic module and instantiate it as many times as necessary.

an automated teller machine. The customer inserts a card with a magnetic strip into a slot, keys in a password, and then performs operations such as deposit to a checking, savings, or credit card account, withdraw from an account; or determine the balance in an account. This type of product is depicted in Figure 14.9. A good way to design such a product is to break it into two pieces, the analyzer and the dispatcher. The analyzer determines the transaction type and passes this information to the dispatcher, which performs the transaction.

As explained in Section 7.2.2, a module has logical cohesion when it performs a series of related operations, one of which is selected by the calling module. The design shown in Figure 14.10 is undesirable, because it has two modules with logical cohesion (Section 7.2.2), edit_transaction and update_any_file. On the other hand, it seems a waste of effort to have five very similar edit modules and five very similar update modules. The

## FIGURE 14.9 A typical transaction-processing system.

![](img/9419ba816871e73387125a555808e12e_494_0.png)

## FIGURE 14.10
A poor design of transaction-processing system.

![](img/9419ba816871e73387125a555808e12e_495_0.png)

solution is software reuse (Section 8.1): A basic edit module should be designed, coded, documented, tested, and then instantiated five times. Each version is slightly different, but the differences are small enough to make this approach worthwhile. Similarly, a basic update module can be instantiated five times and slightly modified to cater to the five different update types. The resulting design has high cohesion and low coupling.
Transaction analysis is summarized in How to Perform Box 14.2.

## 14.5 Data-Oriented Design

The basic principle behind data-oriented design is to design the product according to the structure of the data on which it is to operate. That is, first the structure of the data is determined. Then each procedure is given the same structure as the data on which it operates. There are a number of data-oriented techniques of this type; the most well known are those of Michael Jackson [1975], Warnier [1976], and Orr [1981]. The three techniques share many similarities.

Data-oriented design was never as popular as operation-oriented design and, with the rise of the object-oriented paradigm, it has largely fallen out of fashion. For reasons of space, data-oriented design is not discussed further in this book; the interested reader should consult the references cited in the previous paragraph.

## 14.6 Object-Oriented Design

As previously stated, the Unified Process assumes previous knowledge of object-oriented design (OOD). Accordingly, we now describe OOD and then discuss the design workflow of the Unified Process in Section 14.9.

The aim of OOD is to design the product in terms of objects, that is, instantiations of the classes and subclasses extracted during object-oriented analysis. Classical languages, such as C, and older (pre-2000) versions of COBOL and Fortran do not support objects as such. This might seem to imply that OOD is accessible only to users of object-oriented languages such as Smalltalk [Goldberg and Robson, 1989], C++ [Stroustrup, 2003], Ada 95 [ISO/IEC 8652, 1995], and Java [Flanagan, 2005].

That is not the case. Although OOD as such is not supported by classical languages, a large subset of OOD can be used. As explained in Section 7.7, a class is an abstract data type with inheritance and an object is an instance of a class. When using an implementation language that does not support inheritance, the solution is to utilize those aspects of OOD that can be achieved in the programming language used in the project, that is, to use abstract data type design. Abstract data types can be implemented in virtually any language that supports type statements. Even in a classical language that does not support type statements as such, and hence cannot support abstract data types, it still may be possible to implement data encapsulation. Figure 7.28 depicts a hierarchy of design concepts starting with modules and ending with objects. In those cases where full OOD is not possible, the developers should endeavor to ensure that their design uses the highest possible concept in the hierarchy of Figure 7.28 that their implementation language supports.

The two key steps of OOD are to complete the class diagram and perform the detailed design. With regard to the first step, completing the class diagram, the formats of the attributes need to be determined, and the methods need to be assigned to the relevant classes. The formats of the attributes can generally be deduced directly from the analysis artifacts. For example, in the United States the specifications may state that a date such as December 3, 1947, shall be represented as 12/03/1947 (mm/dd/yyyy format) or in Europe as 03/12/1947 (dd/mm/yyyy format). But, irrespective of which date convention is used, a total of 10 characters is needed.

The information for determining the formats is obtained during the analysis workflow, so the formats could certainly be added to the class diagram at that time. However, the object-oriented paradigm is iterative. Each iteration results in a change to what has already been completed. For practical reasons, then, information should be added to UML models as late as possible. Consider, for example, Figures 13.21 and 13.22, which show the first two iterations of the class diagram of the MSG Foundation case study. Neither of those two iterations shows the attributes of the classes. If the attributes had been determined earlier, they would probably have had to be modified, as well as possibly
