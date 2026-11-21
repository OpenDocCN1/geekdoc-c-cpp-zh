
One recent mention of meta-algorithmics is in the field of software development. While this use of meta-algorithmics is different in nature than how they are used in this book, it is reviewed here to provide comparison. Programming by optimization, or PBO, reviewed in Hoos (2012), is an interesting form of parallelism in which software developers architect a large design space of programs to complete a specific task. Optimized programs for accomplishing the task under different context are automatically selected through a given cost function—for example, speed. Many of the important knowledge generation problems discussed in this book—machine learning, classification, informatics, artificial intelligence, and so on—are NP-hard problems, and as such traditional programming methods can result in systems lacking flexibility and robustness to changes in the context in which the programs operate. A good example of such a system is a global climate model. Increasing rate of change in climate is resulting in increasing complexity in climate prediction, making linear models nonrobust (Benestad and Schmidt, 2009). Similarly, there is increasing complexity in surveillance, web use tracking, and biometric identification due to increased global on-line consumers. In each of these cases, more robust systems are almost guaranteed to come from hybrid, or parallel systems, which can adapt to changes in input without losing relevance.

In Hoos (2012), the term meta-algorithmics refers to the optimization procedure. One example is the stochastic-optimization procedure (Spall, 2003). In Hoos (2012), three classes of meta-algorithmic methods are identified: (1) racing procedures, which focus on parameter optimization; (2) model-free searching procedures including stochastic local search, which include perturbations that are in some ways analogous to mutations to genetic algorithm-inspired approaches; and (3) sequential model-based optimization (SMBO), which uses information gained from parameter configuration—such as gained from racing procedures—to determine promising overall configurations for the system. These optimizations, clearly, have more in common with boosting than they do with first-, second-, and third-order meta-algorithmic approaches that are the primary focus of this book.

### 2.5 Summary

This chapter overviewed and provided insights into how the three main forms of parallelism provided the ability to improve the design of intelligence systems. Parallelism by task defines the structural blocks of the architecture to be individual processes that are performed on the data. Parallel designs using tasks allow the definition of parallel pipelines. Parallelism by component, in contrast, defines the structural blocks of the architecture to be subsets of the overall data set. Parallel designs using components allow the partitioning of data to closely map to the processing capabilities through the distributed system. Finally, parallelism by meta-algorithmics was introduced. Meta-algorithmics are the means by which parallel processing strategies are brought to multiple intelligence generators, each of which acts on the same data and provides output of the same type. First-, second-, and third-order meta-algorithmic patterns are introduced, corresponding to increasing complexity (more variable factors in the design) and in some cases increased tunability. Meta-algorithmics are used for a plethora of algorithm, system, or other intelligent engine optimizations, and examples in a wide array of fields will be illustrated. These patterns and their applications, in fact, will be the main focus of this book, and the nuclei of these patterns will be recognizable in the older parallel processing and hybrid machine intelligence fields.

## References

- Amdahl, G. (1967) Validity of the Single Processor Approach to Achieving Large-Scale Computing Capabilities. AFIPS Conference Proceedings, vol. 30, pp. 483–485. AFIPS Press, Reston, VA.

- Benestad, R. E., and Schmidt, G.A. (2009) Solar trends and global warming. Journal of Geophysical Research-Space Physics, 114 (D14101), 18 pp.

- Dean, J., and Ghemawat, S. (2004) MapReduce: Simplified Data Processing on Large Clusters. Proceedings OSDI ’04, pp. 137–150.

- Dijkstra, E.W. (1959) A note on two problems in connection with graphs. Numerische Mathematik, 1, 269–271.

- Gamma, E., Helm, R., Johnson, R., and Vlissides, J. (1994) Design Patterns: Elements of Reusable Object-Oriented Software. Addison-Wesley, 416 pp.

- Hoos, H.H. (2012) Programming by optimization. Communications of the ACM, 55 (2), 70–80.

- Monash, C. (2007) Are row-oriented RDBMS obsolete? DBSM2, January 22, 2007, http://www.dbsm2.com/2007/01/22/are-row-oriented-rdbms-obsolete (accessed January 11, 2013).

- Spall, J. (2003) Introduction to Stochastic Search and Optimization, John Wiley & Sons, Inc., New York, 618 pp.

## 3 Domain Areas: Where Are These Relevant?

> All generous minds have a horror of what are commonly called ‘Facts’. They are the brute beasts of the intellectual domain.
> —Thomas Hobbes

> Never question the relevance of truth, but always question the truth of relevance.
> —Craig Bruce

### 3.1 Introduction

The primary focus of this book is on meta-algorithmics, the “third form” of parallelism. Parallelism by task and parallelism by component, as overviewed in the previous chapter, are hugely important in systems demanding optimum performance. However, for systems requiring optimal accuracy, robustness to changing input, or flexibility in terms of system architecture, meta-algorithmics are the most promising form of parallelism.

In this chapter, the breadth of the application space for meta-algorithmics as elaborated in the rest of the book is addressed. Turning Hobbes sideways, these “intellectual domains” will be the brute beasts for carrying forth the facts regarding each of the forms of parallelism: by task, by component, and by meta-algorithmics. There are four primary domains, which will be illustrated in each of the chapters on parallelism, that is, Chapters 4–9. In addition, there are eight secondary domains that will be used more sparingly to illustrate either more subtle points about parallelism by task and component, or to illustrate one or more of the 21 different patterns for meta-algorithmics introduced in Chapter 6. Combined, these domains may seem unrelated, and unnecessarily broad to a single book. However, this book aims to show that the types of parallelism described are broadly applicable and perhaps more importantly readily applicable to the architect of any/all intelligent systems. There is no better way to show this than by example.

### 3.2 Overview of the Domains

The primary domains encompass both text and image content, both one-dimensional (1D) and two-dimensional (2D) signal processing, both natural and human-crafted content, and various forms of security. In addition, the primary domains reflect subject areas in which I have some expertise. Real expertise, as in patents, publications, and product development. In order to achieve these goals simultaneously, I selected the following four domains (for the reasons in parenthesis):

- 1. Document understanding (2D signal processing, human-crafted content).

- 2. Image understanding (2D signal processing, natural content).

- 3. Biometrics (1D, 2D, and three-dimensional (3D) signal processing, natural content, authentication security).

- 4. Security printing (1D and 2D signal processing, natural and human-crafted content, various forms of security).

From the above, security printing is noticeable for the breadth of analysis challenges it presents. Indeed, security printing has been a favorite of mine over the years for just that reason. Combining multiple forms of security, imaging, printing, and system architecture technologies into a single ecosystem is certainly hard to resist. Importantly, security printing requires overdesign. If a system can provide variable data printing (VDP), security, and imaging-based data recovery all in one printed mark, then the associated technologies can readily be “backed off” to provide other printed data, secure printing, and content decoding solutions.

Unfortunately, in spite of its great breadth, security printing is the domain least covered by existing literature. Many of the approaches to security printing that have been used in recent years are not covered by books or review papers. Document understanding, image understanding, and biometrics literature is far more mature. For that reason, I will cover security printing in more depth than the other topics in this chapter.

The fields of document and image understanding are also quite broad, with perhaps greater depth in addition. Biometrics is also a personal favorite, as I cannot see its importance ever diminishing with the increasingly difficult CAPTCHA (completely automated public Turing test to tell computers and humans apart) and other Turing test approaches necessary to differentiate man and machine. Even when biometrics for telling two humans apart is no longer a challenge, biometrics for disambiguating a real human from a computer-based representation of that human will be important. Any intelligent system designer in the 2010s and beyond will have to be able to incorporate biometrics into their architecture, just as any artificial intelligence student of the 1990s had to know how to build an artificial neural network.

The secondary domains, while less broad than the four primary domains, are used to elaborate further the parallel processing and parallel analysis approaches comprising the following eight chapters. Image segmentation provides a different, less structured, set of image analysis techniques than document segmentation. Speech recognition, focused on 1D signal processing, borders the technology of biometrics on one side and the broader field of audio analysis on the other side. Medical signal processing also requires advanced 1D signal processing in the case of biopotentials such as electromyograms (EMGs), electroencephalograms (EEGs), and electrocardiograms (ECGs), while readily bridging to 2D medical imaging in the case of
