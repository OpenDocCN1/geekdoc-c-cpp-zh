
a portion of text. Different text elements can be matched relatively, then, by having similar keywords or other salient meta-data. Words with matching lemmas are related conceptually to each other (absolute recognition), whereas words with matching stems may not be (relative recognition).

In imaging applications, correlation between an image and a distortion-free reference image is used to provide absolute recognition. Correlation between an image and a nonreference image is used to provide relative recognition. The differences in correlation can be used for quality assurance, surveillance alerts, tracking, and other object recognition and image understanding applications. Not surprisingly, relative differences in correlation can be used as the input data for clustering.

### 1.11 System-Based Analysis

This chapter has overviewed many of the core technologies used in machine intelligence systems. As systems get larger—cloud computing scale and beyond—it will be increasingly important to be able to treat the individual knowledge generators as black boxes. Though their internal workings vary significantly, their inputs, outputs, and transfer functions should be well understood by the would-be system architect, as this will allow them to be combined in a variety of parallel approaches.

Systems analysis is the study of interacting components that create a system, with the intent of providing a recommendation, usually related to improvement of the deployed system architecture. In this book, system-based analysis is used to further optimize not only the architecture of the system (interaction of components) but also the system components themselves. This is achieved by using three different forms of parallelism—the subject of the next chapter—to optimize the system components. For intelligent systems, these components range from algorithms to large intelligence engines such as automatic speech recognition and image understanding systems.

System-based analysis would be overwhelming without a set of tools to help perform the task. Patterns are essential to direct and even constrain the ways in which to optimize the intelligence components of the system. Much of this book will, in fact, be focused on these patterns.

### 1.12 Summary

This chapter outlined some of the most important technologies used in intelligent systems. These smart systems include machine intelligence, artificial intelligence, data mining, classification, and recognition systems. This chapter provided enough background to highlight the commonalities and differences among the key machine learning approaches; from SVMs to ensemble methods and from Bayesian to regression methods. Adaptive systems, such as genetic algorithms and neural networks, were shown to be robust to different input to output maps. Others, such as Bayesian systems, were shown to improve as more training data and/or successfully completed tasks were available. The wide diversity of machine learning approaches should be viewed as an opportunity, not a worry. The goal of this book is to show how this great diversity can be used to our advantage in designing systems.

This book is aimed at allowing one with a moderate understanding of statistics, calculus, logic, linear systems, and design patterns to be able to architect and deploy more intelligent systems than even the best individual intelligent algorithm designer can achieve. The so-empowered meta-architect must understand both the relative advantages and disadvantages, and both the flexibility and the limitations, of each of the component systems. The meta-architect need not understand these individual technologies well enough to improve them as they are; rather, she must understand how to make them more valuable within a larger system involving two or more intelligent components. Let us now consider the types of systems that will require these new system-based analysis skills.

### References

- Bailey, C.H. and Kandel, E.R. (2008) Synaptic remodeling, synaptic growth and the storage of long-term memory in Aplysia. *Progress in Brain Research*, **169**, 179–198.
- Berk, R.A. (2004) *An Introduction to Ensemble Methods for Data Analysis*, Department of Statistics, UCLA, 34 pp., July 2.
- Bottou, M. and Niyogi, P. (2003) Using manifold structure for partially labelled classification, in *Advances in NIPS*, vol. 15, MIT Press, p. 8.
- Bishop, C.M. (2006) *Pattern Recognition and Machine Learning*, Springer Science + Business Media LLC, New York, 738 pp.
- Breiman, L. (2001) Random forests. *Machine Learning*, **45**, 5–32.
- Breiman, L., Friedman, J.H., Olshen, R.A. and Stone, C.J. (1984) *Classification and Regression Trees*, Wadsworth & Brooks/Cole Advanced Books & Software, Monterey, CA.
- Cortes, C. and Vapnik, V. (1995) Support-vector networks. *Machine Learning*, **20**, 273–297.
- Cox, T.F. and Cox, M.A.A. (1994) *Multidimensional Scaling*, 2nd edn, Chapman & Hall, London, 328 pp.
- Dempster, A.P., Laird, N.M. and Rubin, D.B. (1977) Maximum likelihood estimation from incomplete data via the EM algorithm. *Journal of the Royal Statistical Society: Series B*, **39**, 1–38.
- Dreyfus, P. (1962) *L'informatique. Gestion, Paris*, pp. 240–241.
- Fogel, D.B. (1995) *Evolutionary Computation: Toward a New Philosophy of Machine Intelligence*, IEEE Press, Piscataway, NJ, 272 pp.
- Freund, Y. and Schapire, E. (1996) *Experiments with a New Boosting Algorithm*. Proceedings of the 13th International Conference on Machine Learning, pp. 148–156.
- Goldberg, D.E. (1989) *Genetic Algorithms in Search, Optimization & Machine Learning*, Addison-Wesley, 412 pp.
- Gould, S.J. and Eldredge, N. (1977) Punctuated equilibria: the tempo and mode of evolution reconsidered. *Paleobiology*, **3** (2), 115–151.
- Grenander, U. (2001) General Pattern Theory: A Mathematical Study of Regular Structures. Oxford University Press.
- Hastie, T., Tibshirani, R. and Friedman, J. (2009) *The Elements of Statistical Learning*, 2nd edn, Springer Science + Business Media LLC, New York, 745 pp.
- Ho, T.K. (1998) The random subspace method for constructing decision forests. *The IEEE Transactions on Pattern Analysis and Machine Intelligence*, **20** (8), 832–844.
- Hohm, T. (2003) *Bundling Predictors in R*. Proceedings of the 3rd International Workshop on Distributed Statistical Computing, vol. 3, March 20–22, 10 pp.
- Jacobs, R.A., Jordan, M.I., Nowlan, S.J. and Hinton, G.E. (1991) Adaptive mixtures of local experts. *Neural Computation*, **3** (1), 79–87.
- Jain, A.K., Duin, R.P.W. and Mao, J. (2000) Statistical pattern recognition: a review. *The IEEE Transactions on Pattern Analysis and Machine Intelligence*, **22** (1), 4–37.
- Jolliffe, I.T. (1986) *Principal Component Analysis*, 2nd edn, Springer, New York, 487 pp.
- Kandel, E.R., Schwartz, J.H. and Jessell, T.M. (2000) *Principles of Neural Science*, 4th edn, McGraw-Hill, New York, 1414 pp.
- Kohonen, T. (1982) Self-organized formation of topologically correct feature maps. *Biological Cybernetics*, **43** (1), 59–69.
- Leontes, C.T. (ed.) (1998) *Image Processing and Pattern Recognition*, Academic Press, San Diego, CA, 386 pp.
- Levenberg, K. (1944) A method for the solution of certain non-linear problems in least squares. *Quarterly of Applied Mathematics*, **2**, 164–168.
- Liu, C. and Rubin, R.B. (1998) Maximum likelihood estimation of factor analysis using the ECME algorithm with complete and incomplete data. *Statistica Sinica*, **8**, 729–747.
- Marsland, S. (2009) *Machine Learning: An Algorithmic Perspective*. CRC Press, Boca Raton, FL, 390 pp.
- Roweis, S. and Saul, L. (2000) Nonlinear dimensionality reduction for locally linear embedding. *Science*, **290** (5500), 2323–2326.
- Rumelhart, D.E., Hinton, G.E. and Williams, R.J. (1986) Learning internal representations by back-propagating errors. *Nature*, **323** (9), 533–536.
- Schapire, R.E. (1999) A Brief Introduction to Boosting. Proceedings of the 19th International Joint Conference on Artificial Intelligence, vol. 2, pp. 1401–1406.
- Sewell, M. (2007) *Ensemble Learning*. Department of Computer Science, University College London, April, revised August 2008, 16 pp.
- Simske S. and Matthews, D. (2004) *Navigation Using Inverting Genetic Algorithms: Initial Conditions and Node-Node Transitions*. GECCO 2004, 12 pp.
- Simske, S.J., Li, D., and Aronoff, J.S. (2005) A Statistical Method for Binary Classification of Images. *ACM Symposium on Document Engineering*, pp. 127–129.
- Shawe-Taylor, J. and Cristianini, N. (2004) *Kernel Methods for Pattern Analysis*. Cambridge University Press, 476 pp.
- Tipping, D.R. (1998) The Pattern Recognition Basis of Artificial Intelligence. IEEE Computer Society Press, 369 pp.
- Vapnik, V. (1995) *The Nature of Statistical Learning Theory*. Springer, Berlin, 334 pp.
- Viterbi, A.J. (1967) Error bounds for convolutional codes and an asymptotically optimum decoding algorithm. *IEEE Transactions on Information Theory*, **IT-13**, 260–267.
- Wang, J. and Chang, C.-I. (2006) Independent component analysis-based dimensionality reduction with applications in hyperspectral image analysis. IEEE Transactions on Geoscience and Remote Sensing, **44** (6), 1586–1600.
- Wolpert, D.H. (1992) Stacked generalization. *Neural Networks*, **5** (2), 241–259.
