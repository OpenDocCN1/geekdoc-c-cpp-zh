
Cosmides, L. (1983). Invariance in the acoustic expression of emotion during speech. Journal of Experimental Psychology: Human Perception and Performance, 9, 864-881.

Ekman, P. (1973). Darwin and facial expression: A century of research in review. New York: Academic Press.

Fodslette, M. M. (1993). A scaled conjugate gradient algorithm for fast-supervised learning. Neural Networks, 6, 525-533.

Izard, C. E. (1977). Human emotions. New York: Plenum Press.

Kidani, Y. (1999). Video communication system using portrait animation. In Proceedings of the IEEE Southeastcon '99 (pp. 309-314).

Komiya, R., Mohd Arif, N. A., Ramliy, M. N., Gowri Hari Prasad, T., & Mokhtar, M. R. (1999). A proposal of virtual reality telecommunication system. In Proceedings of the WEC '99 (pp. 93-98).

McGilloway, S., Cowie, R., Douglas-Cowie, E., Gielen, C. C. A. M., Westerijk, M. J. D., & Stroeve, S. H. (2000). Approaching automatic recognition of emotion from voice: A rough benchmark. In Proceedings of the ISCA Workshop on Speech and Emotion (pp. 207-212).

Morishima, S., & Harashima, H. (1991). A media conversion from speech to facial image for intelligent-man-machine interface. IEEE J. on Selected Areas in Comm., 9(4), 594-600.

Nabney, I. (2001). Netlab: Algorithms for pattern recognition, advances in algorithms in pattern recognition. London: Springer-Verlag.

Nakatsu, R., Nicholson, J., & Tosa, N. (1999). Emotion recognition and its application to computer agents with spontaneous interactive capabilities. Paper presented at the International Congress of Phonetic Science (pp. 343-351).

Petrushin, V. A. (1999). Emotion in speech recognition and application to call centers. In Proceedings of the ANNIE '99.

Plutchik, R. (1980). Emotion: A psycho-evolutionary synthesis. New York: Harper and Row.

Rabiner, L. R., & Schafer, R. W. (1978). Digital processing of speech signals. Englewood Cliffs, NJ: Prentice-Hall.

Scherer, K. R. (1986). Vocal affect expression: A review and a model for future research. Psychological Bulletin, 99, 43-165.

Schölkopf, C. J. C., Burges, A. J., & Smola (1998). Advances in kernel methods: Support vector learning. Cambridge, MA: MIT Press.

Tosa, N., & Nakatsu, R. (1996). Life-like communication agent-emotion sensing character MIC and feeling session character MUSE. In Proceedings of the IEEE Conference on Multimedia (pp. 12-19).

Westerdijk, M., & Wiegernick, W. (2000). Classification with multiple latent variable models using maximum entropy discrimination. In Proceedings of the 17th International Conference on Machine Learning (pp. 1143-1150).

This work was previously published in International Journal of Information Technology and Web Engineering, Vol. 3, Issue 1, edited by G. Alkhathib and D. Rine, pp. 53-69, copyright 2008 by IGI Publishing (an imprint of IGI Global).

## Chapter 9: A Graphical User Interface (GUI) Testing Methodology

Zafar Singhera
ZAF Consulting, USA

Ellis Horowitz
University of Southern California, USA

Abad Shah
R & D Center of Computer Science, Pakistan

### ABSTRACT

Software testing in general and graphical user interface (GUI) testing in particular is one of the major challenges in the lifecycle of any software system. GUI testing is inherently more difficult than the traditional and command-line interface testing. Some of the factors that make GUI testing different from the traditional software testing and significantly more difficult are: a large number of objects, different look and feel of objects, many parameters associated with each object, progressive disclosure, complex inputs from multiple sources, and graphical outputs. The existing testing techniques for the creation and management of test suites need to be adapted/enhanced for GUIs, and new testing techniques are desired to make the creation and management of test suites more efficient and effective. In this article, a methodology is proposed to create test suites for a GUI. The proposed methodology organizes the testing activity into various levels. The tests created at a particular level can be reused at higher levels. This methodology extends the notion of modularity and reusability to the testing phase. The organization and management of the created test suites resembles closely to the structure of the GUI under test.

### INTRODUCTION

Graphical user interfaces (GUI) are an important part of any end-user software application today and can consume significant design, development, and testing activities. As much as half of the source code of a typical user-interaction intensive application can be related to user interfaces (Harold, Gupta, & Soffa, 1993; Horowitz & Singhera, 1993). GUIs provide an easier way of using various functions of the application by organizing them in a hierarchy of options and presenting only the options which make sense in the current working context. GUIs help users concentrate on the problem instead of putting efforts in remembering all the options provided by the software application that is being used to solve the problem, or searching for the right option from a huge list of options provided by the application. Graphical user interfaces organize the standard user actions and working paradigms into various components that are presented graphically to the user during various usage and application contexts. GUIs enhance the usability of an application significantly. However it also makes application development, testing and maintenance significantly more difficult (Myers, 1993; Wittel & Lewis, 1991). The nature of GUI applications, their asynchronous mode of operation, nontraditional input and output, and hierarchical structure for user interaction make their testing significantly different and difficult from the traditional software testing.

Functional and regression testing of graphical user interfaces is significantly more complex than testing of traditional non-GUI applications because of the additional complexities mentioned in the previous paragraph. A number of commercial tools, like Mercury Interactive's WinRunner, XRunner and Segue Software's SilkPerformer, are used in the industry to test graphical user interfaces. These tools provide capture/replay capabilities to test a graphical user interface. Although functionality provided by these tools is sufficient for typical record/replay scenarios but they lack an underlying model that can provide more information about the test coverage or to determine the quality of the user interface from a particular functional or implementation perspective. These tools also do not provide a framework that assists in organized and modular testing. The methodology presented in this article uses user interface graphs (UIG) as a framework for organization of test scripts, generation of modular test suites, and coverage analysis of a test execution.

In this article, we propose a methodology for regression testing of graphical user interfaces, with and without a formal specification of the application under test. The remainder of this article is organized as follows: Section 2 highlights some of the best practices and recommendations that help in testing a GUI application in an organized fashion, improve efficiency and effectiveness of testing, reduces possibility of errors, and minimizes repeated work. Section 3 describes the major steps of the proposed methodology. It also introduces a sample X application, called Kxman, which is used to demonstrate the effectiveness of the suggested strategy. Section 4 demonstrates the testing methodology when formal specifications of the application under test are not available. Section 5 illustrates the proposed testing methodology when the formal specifications of the application under test are available. This section also describes the way statistics are collected during a testing activity and how those can be used to improve the quality of the testing. Section 6 points out the situations when a modification to the application under test might require tuning or recapturing of some of the test scripts. Section 7 concludes the article by summarizing our contribution and providing hints about the future related work.

### GUI TESTING: BEST PRACTICES AND RECOMMENDATIONS

In this section, we highlight some of the sought features, well-known best practices and recommendations for planning a testing activity for a graphical user interface.

- Every element of the GUI should be considered as an object uniquely identifiable by a name. The objects should have a well-defined set of parameters and their response to the outside events should also be well defined.
- The testing activity should be planned carefully around a formal model of the application under test. This model should be powerful enough to provide automatic test generation and coverage analysis.
