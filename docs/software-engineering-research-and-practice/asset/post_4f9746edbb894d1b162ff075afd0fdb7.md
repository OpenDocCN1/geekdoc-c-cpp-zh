
To accomplish that, we computed the time each participant took to complete a given modeling task. Also, for each conceptual data schema generated, we observed whether the uniqueness of EHR was represented, and whether terminologies used in health standards were identified and modeled. Observing the software artifact produced by the ArcheER approach (i.e. each ArcheER conceptual scheme), our experiments measure the difference with respect to the ER model in the following aspects: (i) elapsed time for building a conceptual data scheme; (ii) number of redundant entities produced by each conceptual data schema; and (iii) number of entities that represent terminologies and standards in health of each conceptual data schema produced.

To perform our experiments, each selected participant received the following support instruments:
- instruction about the ER model
- instruction about the ArcheER approach
- record sheet
- description of the problem domain.

In our experiments, the following hypotheses were considered: Hypothesis 1 (H1): The use of the ArcheER approach reduced the time needed to build a conceptual data schema of a problem domain. Hypothesis 2 (H2): The use of ArcheER warrants the uniqueness of EHR. Hypothesis 3 (H3): ArcheER allows the identification of terminologies and health standards used in a given problem domain.

The variables considered in our experiments are: F1 – Conceptual Modeling Technique for building data schemes; Level of factor T1: Conceptual scheme designed with the ER model (F1→T1); Level of factor T2: Conceptual scheme designed with the ArcheER model (F1→T2). The metrics collected in our experiments are TSB – Time spent for building the conceptual data schema, QRE – Quantity of redundant entities and QEK – Quantity of entities characterizing knowledge (terminologies and standards). The subjects selected to take part in this study were divided into two working groups (i.e. G1 and G2), chosen by lottery. To eliminate the influence of previous experience of the selected subjects, we used the design of Latin Square experiment 2x2. Considering that Exp1 and Exp2 correspond to the experimental objects that were randomly attributed by lottery to the variables, the experiment design is described in Figure 3a.

| Design | Group 1 | Group 2 |
| :--- | :--- | :--- |
| Exp1 Exp2 | TSB QRE QEK | TSB QRE QEK |
| G1 F→T1 F→T2 | Stat t 4.73 12.57 10.66 | 0.40 7.44 4.35 |
| G2 F→T2 F→T1 | Student 1.79 1.81 1.75 | 1.76 1.83 1.81 |

Figure 3. Design and statistical results

For interpreting the raised hypothesis, we have used the t distribution test. This test is often chosen when the average population is less than 30 and there is a normal (or approximately normal) distribution. For this work, the distribution of t sampling with n-1 degrees of freedom was adopted. Figure 3b has the values of each metric computed after the application of statistical tests.

![](img/c6b1bfa9df48bd78e0ae00d345623c12_251_0.png)

Figure 4. Results of experimental design

Results indicated that the time for building a conceptual data schema is similar for both modeling approaches. However, for the other two metrics, it is possible to say that, as shown in Figure 4a, the quantity of redundant entities in conceptual schemes designed by the ER Model is greater than the respective number of redundant entities in schemes designed using ArcheER. Moreover, the quantity of redundant entities was reduced in 77.5% for group 1 and in 89.2% for group 2 with the adoption of ArcheER approach. Actually, in conventional modeling, for each new role an actor plays in a health domain, new instances are created to represent it, which possibly generates data redundancy in the DBMS – i.e., if a doctor needs to be represented as a patient, a new instance of person is created by storing information about this person redundantly in the EHR.

Regarding the quantity of entities that denote knowledge, the ArcheER approach identified more entities than the ER approach, as shown in Figure 4b. This increase represents a gain of 75.7% for group 1 and 82.1% for group 2. As the use of health terminologies and standards is common in the Health domain, the previous identification of terminologies and standards during the conceptual modeling phase can provide a better understanding of which archetypes are needed for an application to generate knowledge during runtime.

## 4.2 Modeling an outpatient emergency with ArcheER

In this section, we describe the main difficulties encountered in modeling HIS using traditional approaches, and later we comment on the advantages of modeling HIS using ArcheER. For the sake of didactics, we present in Figure 5 a data schema extracted from a HIS produced by manufacturers of a Health Software in Brazil. This HIS constitutes an ambulatory emergency that is performed daily at a Hospital located in Northern Brazil.

Observing the data schema, it is possible to see that the initial difficulty is due to the variety of roles played by the actors in a Health domain, such as workers of a hospital, physicians responsible for patient care, nurses, and other health professionals that sometimes acts as health care providers, but occasionally might be seen as a patient who receives care themselves. Besides, the current approaches for database modeling do not provide any constraints to limit this redundancy. Actually, in conventional modeling, for each role played by an actor in a Health domain, new instances are created to represent it, and thus data redundancy may be added to the DBMS.

clinical care, administrative) by means of a role played. In this case, if necessary, only new instances of the roles played by an actor are created, keeping its most generic characteristics preserved, thus ensuring the uniqueness of EHR. As Figure 6 shows, all relationships having an entity that represents patient (i.e. OutPatient) are established by means of the roles identified in the described application.

![](img/c6b1bfa9df48bd78e0ae00d345623c12_252_0.png)

![](img/c6b1bfa9df48bd78e0ae00d345623c12_252_1.png)

It is possible to see, in Figure 5, that entities representing demographic information (i.e. Doctor, Hospital, Hospital_Staff, Patient and Nursing_Staff) reflect this modeling practice. In other words, if an actor plays a role, new instances are created for each entity, making their information redundant in the EHR.

Figure 7 portrays entities that model clinical care, administrative and knowledge information. Entities Snomed, List_Presc and ICD show the knowledge modeled in the ArcheER conceptual schema. The first entity expresses the terminology and constraints of health care regarding the construction of laboratory examinations, while the entity Item_Presc models an internal coding that standardizes the prescription items of a hospital. Finally, the entity ICD represents the terminology used to define the patient diagnosis internationally.

In the ArcheER model proposal, actors are modeled in their more generic way, with new instances being created from the roles played. Therefore, an actor may have several roles in an organization and still keep its record unique. As shown in Figure 6, the entity Person_EHR represents the most generic characteristics of the actor, while entities Hospital_Staff, Patient, Nursing_Staff and Doctor represent the roles played by this actor in EHR. To play a role, the actor must have training that qualifies them to perform the referred role – in this case, the Council entity illustrated in Figure 6 represents the professional record that the actor needs to have in order to play the role of a physician.

![](img/c6b1bfa9df48bd78e0ae00d345623c12_252_2.png)

Besides the roles played in a Health domain, an actor may take the form of an organization that provides health services, or that is directly involved in the application context. In this sense, the entity Hospital of Figure 7 represents the organization responsible for providing services to the patient. This case shows that the advantages of the ArcheER model go beyond the input of demographic information into the EHR modeling: due to the specified constraints, a demographic entity may only be related to other concepts of EHR (i.e.

For modeling clinical care information, ArcheERCASE provides the following entities types: Admin_Entry, Observation, Evaluation, Instruction, Action and Activity. All those types represent abstractions of clinical concepts found in
