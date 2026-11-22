design consists of modules with high cohesion. Consequently, stepwise refinement, the foundation of so many other software engineering techniques, also underlies data flow analysis. In fairness, it should be pointed out that minor modifications might have to be made to the decomposition to achieve the lowest possible coupling. Data flow analysis is a way of achieving high cohesion. The aim of component/structured design is high cohesion but also low coupling. To achieve the latter, sometimes it is necessary to make minor modifications to the design. For example, because DFA does not take coupling into account, control coupling may arise inadvertently in a design constructed using DFA. In such a case, all that is needed is to modify the two modules involved so that data, and not control, are passed between them.

# 14.3.1 Mini Case Study Word Counting

Consider the problem of designing a product that takes as input a file name and returns the number of words in that file, similarly to the UNIX wc utility.

Figure 14.3 depicts the data flow diagram. There are five modules. Module read_file_name reads the name of the file, which then is validated by validate_file_name. The validated name is passed to count_number_of_words, which does precisely that. The word count is passed on to format_word_count, and the formatted word count finally is passed to display_word_count for output.

Examining the data flow, the initial input is file_name. When this becomes validated_file_name, it still is a file name and therefore has not lost its quality of being input data. But consider module count_number_of_words. Its input is validated_file_name, and its output is word_count. The output from this module is totally different in quality from the input to the product as a whole. It is clear that the point of highest abstraction of input is as indicated on Figure 14.3. Similarly, even though the output from count_number_of_words undergoes some sort of formatting, it is essentially output from the time it emerges from module count_number_of_words.

The point of highest abstraction of output therefore is as shown in Figure 14.3.

The result of decomposing the product using these two points of highest abstraction is shown in the structure chart of Figure 14.4. This figure also reveals that the data

FIGURE 14.3 The first refinement of the data flow diagram.

![](bbox=[0.05, 0.74, 0.9, 0.85])

Input to here
Output from here
Point of highest abstraction of input
Point of highest abstraction of output