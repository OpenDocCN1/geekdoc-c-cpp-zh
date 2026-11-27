To accomplish that, we computed the time each participant took to complete a given modeling task. Also, for each conceptual data schema generated, we observed whether the uniqueness of EHR was represented, and whether terminologies used in health standards were identified and modeled. Observing the software artifact produced by the ArcheER approach (i.e. each ArcheER conceptual scheme), our experiments measure the difference with respect to the ER model in the following aspects: (i) clasped time for building a conceptual data scheme; (ii) number of redundant entities produced by each conceptual data schema; and (iii) number of entities that represent terminologies and standards in health of each conceptual data schema produced.

To perform our experiments, each selected participant received the following support instruments: a) instruction about the ER model, b) instruction about the ArcheER approach, c) record sheet, and d) description of the problem domain. In our experiments, the following hypotheses were considered: Hypothesis 1 (H1): The use of the ArcheER approach reduced the time needed to build a conceptual data schema of a problem domain. Hypothesis 2 (H2): The use of ArcheER warrants the uniqueness of EHR. Hypothesis 3 (H3): ArcheER allows the identification of terminologies and health standards used in a given problem domain.

The variables considered in our experiments are: F1 – Conceptual Modeling Technique for building data schemes; Level of factor T1: Conceptual scheme designed with the ER model (F1→T1); Level of factor T2: Conceptual scheme designed with the ArcheER model (F1→T2). The metrics collected in our experiments are TSB – Time spent for building the conceptual data schema, QRE – Quantity of redundant entities and QEK – Quantity of entities characterizing knowledge (terminologies and standards). The subjects selected to take part in this study were divided into two working groups (i.e. G1 and G2), chosen by lottery. To eliminate the influence of previous experience of the selected subjects, we used the design of Latin Square experiment 2x2. Considering that Exp1 and Exp2 correspond to the experimental objects that were randomly attributed by lottery to the variables, the experiment design is described in Figure 3a.

| Design | Group 1 | Group 2 |
| :--- | :--- | :--- |
| Exp1 Exp2 | TSB QRE QEK | TSB QRE QEK |
| G1 F→T1 F→T2 | Stat t 4.73 12.57 10.66 | 0.40 7.44 4.35 |
| G2 F→T2 F→T1 | Student 1.79 1.81 1.75 | 1.76 1.83 1.81 |

Figure 3. Design and statistical results

For interpreting the raised hypothesis, we have used the t distribution test. This test is often chosen when the average population is less than 30 and there is a normal (or approximately normal) distribution. For this work, the distribution of t sampling with n-1 degrees of freedom was adopted. Figure 3b has the values of each metric computed after the application of statistical tests.

![](bbox=[0.57, 0.08, 0.87, 0.36])

Figure 4. Results of experimental design

Results indicated that the time for building a conceptual data schema is similar for both modeling approaches. However, for the other two metrics, it is possible to say that, as shown in Figure 4a, the quantity of redundant entities in conceptual schemes designed by the ER Model is greater than the respective number of redundant entities in schemes designed using ArcheER. Moreover, the quantity of redundant entities was reduced in 77.5 % for group 1 and in 89.2 % for group 2 with the adoption of ArcheER approach. Actually, in conventional modeling, for each new role an actor plays in a health domain, new instances are created to represent it, which possibly generates data redundancy in the DBMS – i.e., if a doctor needs to be represented as a patient, a new instance of person is created by storing information about this person redundantly in the EHR.

Regarding the quantity of entities that denote knowledge, the ArcheER approach identified more entities than the ER approach, as shown in Figure 4b. This increase represents a gain of 75.7% for group1 and 82.1% for group 2. As the use of health terminologies and standards is common in the Health domain, the previous identification of terminologies and standards during the conceptual modeling phase can provide a better understanding of which archetypes are needed for an application to generate knowledge during runtime.

# 4.2 Modeling an outpatient emergency with ArcheER

In this section, we describe the main difficulties encountered in modeling HIS using traditional approaches, and later we comment on the advantages of modeling HIS using ArcheER. For the sake of didactics, we present in Figure 5 a data schema extracted from a HIS produced by manufacturers of a Health Software in Brazil. This HIS constitutes an ambulatory emergency that is performed daily at a Hospital located in Northern Brazil.