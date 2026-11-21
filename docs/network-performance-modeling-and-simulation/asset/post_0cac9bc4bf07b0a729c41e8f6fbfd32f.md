
## 8.5. FINAL REMARKS

Hierarchical Modeling is a standard performance modeling technique based on the decomposition and aggregation method 15 which can be applied both to the model definition and to the model analysis. In model analysis, this technique, starting from the queueing model representing the system, decomposes the model in submodels, where each submodel corresponds to a subset of the model's queues. Then it replaces one (or more) submodel with a single node representing the appropriate model behavior (i.e. service discipline, arrival rate, etc.). The resulting model (aggregate model) is solved with a reduced computational complexity. There are several aspects that make HM clearly more favourable than an unstructured approach. First of all, the analysis of a complex system is reduced to solutions of simpler and smaller models. The complexity in space and time of the solution can thus be reduced dramatically using a suitable number of hierarchical levels. The possibility of using several solutions to resolve the submodels in phases 2 (submodels solution) and 3 (aggregate model solution) of the hierarchical methodology is also of fundamental importance. In particular, the Hybrid Simulation technique is the most promising technique to be used in the model analysis. The Hybrid Simulation potential speed-up results from the fact that the submodel needs to be solved only for a small portion of the simulation in order to create its aggregate representation. Then in the simulation of the entire model, the potentially large number of events that would have occurred when a customer passed through the submodel are replaced by only two events: the arrival and departure of the customer from the composite queue. Finally, another advantage of using HM and HS is that the system structure can be exploited to identify suitable partitions that will help to reduce the number of submodels to solve in the aggregation phase. For example, if the model has a certain number of submodels that are similar or symmetrical, this may reduce the cost of the solution of such submodels. Summarizing, HM analysis yields the following advantages:

- The analysis of a complex model is reduced to the analysis of smaller models with reduced dimension.
- Different performance goals can be defined at various levels of the hierarchy
- Different solution techniques can be applied at steps 2 and 3 of the HM analysis algorithm (see Section 8.3).
- Model decomposition can be performed by exploiting the structure of the model itself.

HM methodology and HS techniques have sometimes been used in the analysis of computer-network problems. However, the advantage and drawbacks of these techniques have not been analyzed with respect to pure simulation. Here we have shown the advantages of the HM methodology and HS technique, with respect to an unstructured approach, for the evaluation of the performance of a simple distributed system. Results obtained indicate that using combined analytical and simulation techniques to solve the model allows us to study the system at a greater level of detail than that allowed by using models and solution techniques that are purely analytical. Further, there is a lower execution cost than when simulation alone is used. In fact, comparing HS and PS highlights the execution time saving that is tied to the simulation of the aggregate model with respect to the simulation of the global model, and how this saving depends on the size of the aggregate submodel and on the aggregation procedure used. In addition, the aggregation procedure influences the approximation error. When the aggregation procedure is applied to a model based on the analysis of the study itself. In the case we have examined, if the aim is maximum reduction of costs, then we should use the procedure that defines the aggregate node with IS; whereas if we want to keep the approximation error low then we should use the procedure that defines the FIFO k-limited server vacation aggregate node.

According to the results presented in this chapter these techniques (i.e., HM and HS) could be successfully exploited to solve some important networking problems such as the analysis of the impact of user mobility on wireless-network architectures. Wireless networks are based on a set of base stations interconnected through the wired network. Each base station controls a small cellular environment (cell), and the wireless terminals inside a cell, via a radio terminal, communicate with the base station that cell refers to. Wireless terminals can be either static (i.e., terminals of this type always remain inside the same cell), or dynamic (i.e., the base station which controls the transmissions of this type of terminals changes in the long run). The analysis of a wireless network, with pure simulative techniques, becomes rapidly intractable with the increase of the number of cells. In this case, the Hierarchical Modeling method and Hybrid Simulation is a suitable and cost-efficient approach to evaluate the quality of service experienced by different types of wireless terminals.

There are two main features that make the HM and HS techniques attractive. First, the system is made up of a large number of cells which have the same structure. Second, the interactions among cells (these interactions are caused by dynamic resources performing the handoff operations) in general are weak, i.e., cells can interact only with a few other cells. Hence the model of this system can be decomposed into a large number of submodels which exhibit the same behavior and which have weak interactions (near-decomposability property).

## 8.6. REFERENCES

- 1. ANSI, FDDI Token Ring Media Access Control, (ANSI X3.139, New York, 1987).
- 2. K. BAGCHI, P.DAS AND B.BHAUMIK, Microprocessing and Microprogramming. 16, 277 (1985).
- 3. S. BALSAMO, G. IAZEOLLA, IEEE Trans. Soft. Eng. 8, 298 (1982).
- 4. S. BALSAMO, M. CAPPUCCIO, L. DONATIELLO, R. MIRANDOLA, in: Proc. of the 2nd Int. Conf. on Hybrid Simulation Modeling in Perf. SCS 90, (Calgary, Canada 1990), 30-37.
- 5. S. BALSAMO, R. MIRANDOLA, Technical Report RI.95.10, (Laboratory for Computer Science, Universita di Roma Tor Vergata, July 1995).

The paper presents algorithms both for applying HM both in model definition and in model analysis. The focus is on hybrid simulation. A comparison is presented between hybrid simulation in HM and pure simulation in the solution of extended queueing networks. This comparison between the two methodologies leads to the identification of a set of criteria for HM analysis.

- 6. F. BASKETT, M.K. CHANDY, R.R. MUNTZ, F.G. PALACIOS, J. ACM, 22, 248 (1975).
- 7. P. BERTOLAZZI, G. GALLAGER, Data Networks, (Prentice-Hall International Inc., Englewood Cliffs, New Jersey, 1992).
- 8. A. BLUM, L. DONATIELLO, P. HEIDELBERGER, S.S. LAVENBERG, E. MAC NAIR, in: Proc. International Conference on Modelling Techniques and Tools for Performance Analysis, (INRIA, 1984), 1-18.
- 9. S. C. CHOW, W.J. PAUL, Perf. Eval. 5, 175 (1985).
- 10. J.C. BROWNE, et al., Proc. IEEE 63, 966 (1975).
- 11. BUZEN J.P., CACM 16, 527 (1973).
- 12. K.M. CHANDY, U. HERZOG, L. WOO, IBM Journal of Research and Development 1, 36 (1975).
- 13. M. CONTI, E. GREGORI, L. LENZINI, "Metropolitan Area Networks", in: Communication Protocols, Modeling and Performance Evaluation, (LNCS, Springer-Verlag, Berlin, 1993), 729, 81. Donatiello and R. Nelson (Springer Verlag, Berlin, 1993), 729, 81.
- 14. A.E. CONWAY, IEEE JSAC, 9, 1 (1991).

This paper defines a methodology for a hierarchical analysis of network architectures defined according to the OSI reference model.

- 15. P.J. COURTOIS, CACM 18, 337 (1975).
- 16. P.J. COURTOIS, Decomposability: Queueing and Computer System Applications (Academic Press, New York, 1977).

Courtois presents the application of decomposition and aggregation techniques to solve a generic markovian network, and, more specifically, an exponential queueing network. A bound on the approximation error, and a sufficient condition for decomposability are given in terms of network parameters.

- 17. D. FERRARI, G. SERAZZI, A. ZEIGNER. Measurement and Tuning of Computer Systems (Prentice Hall, Englewood Cliffs, NJ, 1983).
- 18. J. FROST, W.W. LAURE, K.S. SHANMUGAN, IEEE JSAC, 6, 146 (1988).

A review of efficient solution techniques for the prediction of performance indices of communication systems. The focus is on hybrid modeling and the use of variance reduction technique.
