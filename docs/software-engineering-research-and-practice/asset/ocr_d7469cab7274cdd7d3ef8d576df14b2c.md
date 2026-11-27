The advantages found with the use of SOA can be analyzed on two levels: - tactical advantages: focus on software reuse, thus increasing productivity and greater flexibility; - Strategic advantages: focus on the global architecture, which are improved when aligned with the business [13].

# ## 3. Proposed Approach

Sistemas de software já construídos e implantados requerem manutenção. Às vezes, é necessário realizar grandes mudanças nas regras de negócio.

Based on presented concepts and traditions, this paper proposes an approach to flexibilize business rules from source-code. The approach aims at providing a practical way for the easing of business rules in the source-code of information systems, identifying duplications and similarities between them. Furthermore, the approach using predefined heuristic identifies the degree of complexity, the need for flexibility and better software engineering concept of being employed to perform the same easing.

The Figure 1, shows an overview of the proposed approach described in Business Process Model and Notation (BPMN). The process consists of three activities: Extract business rules, Refactor business rule and Validate refactoring.

The approach used as input the source-code of information systems. From the source, the Extract Business Rules activity generates a document containing the identified rules and its dependencies. From this document, the Refactor Business Rule activity applies a set of heuristic rules to select the business rule that needs to be refactored becoming more flexible and makes use of software engineering concepts for this. In this activity, if required, adjustments to the database will be realized. The next activity Validate Refactoring applies the concepts verification and software validation to prove that the business rule refactored maintains its functionality and performance. Finally, we have as a result a new source-code.

# ### 3.1 Business Rules Extraction

The activity of extracting business rule will use the source-code of the System. An analysis will be conducted to identify and extract the business rules contained in the system code. For this process it is being used the tool case JBrex that meets the needs of this study. The tool is a static analysis of source code, identifying the business rules, its occurrences and generates resources that allow tracing them [14]. The Figure 2, illustrates an example containing the information that is returned by JBrex. This example illustrates the identification of the business rule "ProximoPerfil". In addition to returning the operations for the business rule file also shows the granularity of the functions that make use of the same [14].

The JBrex has a feature that permits to maintain traceability with the source code. Upon analysis of the code and

detection of the rules, annotations are included which allows for the traceability between the generated document and the corresponding part of the code. The Figure 3, illustrates how is the identification [14].

# ### 3.2 Refactoring Business Rules

Each business rule identified will be analyzed by verifying the need for flexibility. This analysis will be supported by pre-defined heuristics. For this project were defined 17 heuristics. Among the heuristics it can be mentioned that analyzes the complexity of the rules and analyzing the number of parameters defined for the rule.

A list of rules is generated, one-by-one the rules will be reviewed by heuristics in order to determine the best method to use in relaxation. These heuristics have been defined following the standards used in software engineering. For this project were defined 10 heuristics of flexibilization, this number may increase during project execution. Among the heuristics, one can cite that include: parameterization of all fixed values and rule of outsourcing, through the use of SOA, when it is used in many different points of system.

# ### 3.3 Validate refactoring

Once the refactoring stage of business rules is completed, tests should be performed in order to verify and validate that the change made in the code is functional and, especially if the features of the rules have not changed.

For this approach were set to be executed such inspection. These tests serves to verify the new code written in refactoring. This type of testing work statically and allows various defects can be found in a single inspection. Not having the need to run the system and test of refactorings that did not undergo this type of testing becomes less costly as it will be applied only in artifacts that have changed [15] [12].

After complete inspection tests and corrected the faults found, the approach provides verification and validation tests must prove that the system has confidence and is ready for use. The verification is to check whether the system meets the functional and non-functional requirements specified, since the validation aims to ensure that the system meets expectations and customer requirements [15] [12].

Even as the aim of easing of business rules, a point that should be tested is the improved performance of the business rule, then tests should be performed comparing the performance of the previous version with the new refactored version of the business rule. To meet this objective performance tests will be performed and the performance in the implementation of the rules will be measured and compared [12].

To prove the improvement in performance tests will be load testing compounds - it will check whether the new routines support a given desired load; estres test - that will determine the maximum capacity of the new routines of the