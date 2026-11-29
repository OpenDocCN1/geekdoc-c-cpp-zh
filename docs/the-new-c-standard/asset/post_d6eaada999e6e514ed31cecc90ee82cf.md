
in some future standard.

declaration specifiers. This issue is also discussed elsewhere.

## Other Languages

This restriction is required by the syntax of many programming languages.

## 6.11.6 Function declarators

function declarators future language directions
The use of function declarators with empty parentheses (not prototype-format parameter type declarators) is an obsolescent feature.

### Commentary

This position has not changed since the publication of the C90 Standard.

### Rationale

It was obviously out of the question to remove syntax used in the overwhelming majority of extant C code, so the Standard specifies two ways of writing function declarations and function definitions. Characterizing the old style as obsolescent is meant to discourage its use and to serve as a strong endorsement by the Committee of the new style. It confidently expects that approval and adoption of the prototype style will make it feasible for some future C Standard to remove the old style syntax.

function declarators future language directions
Removing support for this form of declaration could also impact its definition.

### Coding Guidelines

If the guideline recommendation specifying the use of function prototypes is followed then any future change will not be an issue.

## 6.11.7 Function definitions

function definitions future language directions
The use of function definitions with separate parameter identifier and declaration lists (not prototype-format parameter type and identifier declarators) is an obsolescent feature.

### Commentary

This position has not changed since the publication of the C90 Standard. The issues are the same as for function declarators.

## 6.11.8 Pragma directives

Pragma directives future language directions
Pragmas whose first preprocessing token is STDC are reserved for future standardization.

### Commentary

The Committee is claiming a very limited subset of possible pragma directives for their own future use. However, this does not mean that any future standard pragma directives will have STDC as the third preprocessing token.

### C90

Support for this form of pragma directive is new in C99.

## 6.11.9 Predefined macro names

Predefined macro names future language directions
Macro names beginning with __STDC_ are reserved for future standardization.

### Commentary

The C90 Standard reserved identifiers that began with two underscores in the library. This specification appears in a language clause and would imply that this set of spellings is reserved for use by the preprocessor (perhaps for predefined macro names).

### C90

The specification of this reserved set of macro name spellings is new in C99.

## References

- 1. T. Aamodt and P. Chow. Numerical error minimizing floating-point to fixed-point ANSI C compilation. In 14th Workshop on Media Processors and Digital Signal Processing, Nov. 1999.
- 2. P. L. Ackerman and D. E. Heggestad. Intelligence, personality, and interests: Evidence for overlapping traits. Psychological Bulletin, 121(2):219-245, 1997.
- 3. E. N. Adams. Optimizing preventive service of software products. IBM Journal of Research and Development, 28(1):2-14, 1984.
- 4. P. A. Adams and J. K. Adams. Confidence in the recognition and naming of words: The ability to spell. American Journal of Psychology, 73:544-552, 1960.
- 5. V. Agarwal, M. S. Hrishikesh, S. W. K. Dougl, and Burger. Clock rates versus IPC: The end of the road for conventional microarchitectures. In Proceedings of the 27th Annual International Symposium on Computer Architecture, 2000.
- 6. Agere Systems. DSP16000 Digital Signal Processor Core Integration Manual. Agere Systems, mm02-026winf.fin, June 2002.
- 7. F. Ahmad and G. Kondrak. Learning a spelling error model from search query logs. In HLT '05: Proceedings of Human Language Technology Conference and Conference on Empirical Methods in Natural Language Processing, pages 955-962, Oct. 2005.
- 8. A. V. Aho and S. C. Johnson. Optimal code generation for expression trees. Journal of the ACM, 23(3):488-501, 1976.
- 9. V. Aho, A. S. C. Johnson, and J. D. Ullman. Code generation for expressions with common subexpressions. Journal of the ACM, 24(1):146-160, 1976.
- 10. A. V. Aho, R. Sethi, and J. D. Ullman. Compilers: Principles, Techniques, and Tools. Addison-Wesley, 1985.
- 11. A. Aiken, J. S. Foster, J. Kodumal, and T. Terauchi. Checking and inferring local non-aliasing. In SIGPLAN Conference on Programming Language Design and Implementation PLDI’03, pages 129-140, June 2003.
- 12. A. Ailamaki, D. J. DeWitt, M. D. Hill, and D. A. Wood. DBMSs on a modern processor: Where does time go? In M. P. Atkinson, M. E. Orlowska, P. Valduriez, S. B. Zdonik, and M. L. Brodie, editors, Proceedings of the Twenty-fifth International Conference on Very Large Databases, pages 266-277, Los Altos, CA 94022, USA, Sept. 1999. Morgan Kaufmann Publishers.
- 13. M. M. Al-Jarrah and J. S. Toran. An empirical analysis of COBOL programs. Software-Practice and Experience, 9:341-359, 1979.
- 14. J. S. Alexander, M. W. Bailey, B. R. Childers, J. W. Davidson, and S. Jinturkar. Memory bandwidth optimizations for wide-bus machines. Technical Report CS-92-24, Department of Computer Science, University of Virginia, Aug. 4 1992.
- 15. P. C. Algorithms. Brett kessler. Transactions of the Philological Society, 103(2):243-260, 2005.
- 16. F. E. Allen. Control flow analysis. SIGPLAN Notices, 5(7):1-19, 1970.
- 17. J. E. Allen. Maintaining knowledge about temporal intervals. Communications of the ACM, 26(11):832-843, 1983.
- 18. P. A. Allen, B. Wallace, and T. A. Weber. Influence of case type, word frequency, and exposure duration on visual word recognition. Journal of Experimental Psychology: Human Perception and Performance, 21(4):914-934, 1995.
- 19. R. Allen and K. Kennedy. Optimizing Compilers for Modern Architecture. Morgan Kaufmann Publishers, 2002.
- 20. E. M. Altmann. Near-term memory in programming: A simulation-based analysis. International Journal of Human-Computer Studies, 54:189-210, 2001.
- 21. E. M. Altmann. Functional decay of memory for tasks. Psychological Research, 66(4):287-297, 2002.
- 22. Altrium BV. C166/ST10 v8.0 C Cross-Compiler User’s Guide. Altrium BV, 2003.
- 23. C. Alvarez, J. Corbal, E. Salami, and M. Valero. On the potential of tolerance to faults for multimedia applications. In Proceedings of the 15th International Conference on Supercomputing, pages 218-228. ACM Press, Apr. 2001.
- 24. C. J. Alverson, M. Carreras, and M. de Vega. Syllable-frequency effect in visual word recognition: Evidence of sequential-type processing. Psicologica, 21:341-374, 2000.
- 25. R. Alverson. Integer division using reciprocals. In P. Kornerup and D. W. Matula, editors, Proceedings of the 10th IEEE Symposium on Computer Arithmetic, pages 186-190, Grenoble, France, 1991. IEEE Computer Society Press, Los Alamitos, CA.
- 26. R. Alverson, D. Callahan, D. Cummings, B. Koblenz, A. Porterfield, and B. Smith. The tera computer system. 1990 International Conference on Supercomputing, pages 1-16, 1990. Published as Computer Architecture News 18:3.
- 27. L. A. N. Amaral, A. Scala, M. Barthélémy, and H. E. Stanley. Classes of small-world networks. Proceedings of the National Academy of Sciences, 97(21):11149-11152, Oct. 2000.
- 28. AMD. Software Optimization Guide for AMD Athlon 64 and AMD Opteron Processors. Advanced Micro Devices, Inc, 3.03 Edition, Sept. 2002.
- 29. AMD. AMD64 Architecture Programmer’s Manual Volume 1: Application Programming. Advanced Micro Devices, Inc, 3.09 edition, Sept. 2003.
- 30. Z. Ammarguellat. A control-flow normalization algorithm and its complexity. Software Engineering, 18(3):237-251, Mar. 1992.
- 31. Analog Devices, Inc. ADSP-21065L SHARC DSP Technical Reference. Analog Devices, Inc, 2.0 edition, July 2003.
- 32. Analog Devices, Inc. C/C++ Compiler and Library Manual for SHARC Analog Devices, Inc, 4.0 edition, Jan. 2003.
- 33. L. Ø. Andersen. Program Analysis and Specialization for the C Programming Language. PhD thesis, DIKU, University of Copenhagen, May 1994.
- 34. J. R. Anderson. Interference. The relationship between response latency and response accuracy. Journal of Experimental Psychology: Human Learning and Memory, 7(5):326-343, 1981.
- 35. J. R. Anderson. Cognitive Psychology and its implications. Worth Publishers, fifth edition, 2000.
- 36. J. R. Anderson. Learning and Memory: An Integrated Approach. John Wiley & Sons, Inc, second edition, 2000.
- 37. J. R. Anderson and C. Lebiere. The Atomic Components of Thought. Lawrence Erlbaum Associates, 1998.
- 38. J. R. Anderson and R. Milson. Human memory: An adaptive perspective. Psychological Review, 96(4):703-719, 1989.
- 39. S. Andrews. Frequency and neighborhood effects on lexical access: Lexical-similarity and transposed-letter nonidentity. Journal of Memory and Language, 35:775-800, 1996.
- 40. S. Andrews. The effect of orthographic similarity on lexical retrieval: Resolving neighborhood conflicts. Psychonomic Bulletin & Review, 4(4):439-461, 1997.
