
- Verification tests should include plans for convergence studies. The discretization used in the numerical algorithm should be decreased (usually halved) and the change in the solution assessed.

- Confidence can be built in a numerical algorithm by comparing the results to another program that overlaps in functionality. If the test results do not agree, then one, possibly both of the programs is incorrect.

- The verification plan should also include test plans for nonfunctional requirements, like accuracy, performance, and portability, if these are important implementation goals. Performance tests can be planned to describe how the software responds to changing inputs, such as problem size, condition number etc. Verification plans can include relative comparisons between the new implementation and competing products [106].

In addition to system test cases, the verification plan should outline other testing techniques that will be used to build confidence. For instance, the plan should describe how unit test cases will be selected, although the creation of the unit test cases will have to wait until the design is complete. The test plan should also identify what, if any, code coverage metrics will be used and what approach will be employed for automated testing. If other testing techniques, such as mutation testing, or fault testing [114], are to be employed, this should be included in the plan. In addition to testing, the verification plan should mention the plans for other techniques for verification, such as code walkthroughs, code inspections, correctness proofs etc. [71, 114].

Validation is also included in the V&V plan. For validation, the document should identify the experimental results for comparison to the simulated results. If the purpose of the code is a general purpose mathematical library there is no need for a separate validation phase.

Figure 2.3 shows proposed template for capturing the V&V plan. The first two sections cover general and administrative information, including the composition of the testing team and important deadlines. The “Evaluation” section fleshes out the methods, tools and techniques while the “System Test Description” provides an example of a system test. In an actual V&V report, there would be multiple instances of this section, each corresponding to a different system test. In cases where validation tests are appropriate, each validation test would also follow this template.

The corresponding document for the V&V plan is the V&V report. Once the implementation and other documentation is complete, the V&V activities take place. The results are summarized in the report, with enough detail to convince a reader that all the planned activities were accomplished. The report should emphasize those changes that were made in a response to issues uncovered during verification and validation.

| Section | Page |
|---|---|
| 1 General Information | 2 |
| 1.1 Purpose | 2 |
| 1.2 Scope | 2 |
| 1.3 Overview of Document | 3 |
| 2 Plan | 4 |
| 2.1 Software Description | 4 |
| 2.2 Test Team | 4 |
| 2.3 Milestones | 4 |
| 2.3.1 Location | 4 |
| 2.3.2 Dates and Deadlines | 4 |
| 2.4 Budget | 5 |
| 3 Evaluation | 6 |
| 3.1 Methods and Constraints | 6 |
| 3.1.1 Methodology | 6 |
| 3.1.2 Extent of Testing | 6 |
| 3.1.3 Test Tools | 6 |
| 3.1.4 Test Environment | 6 |
| 3.1.5 Evaluation Constraints | 7 |
| 3.2 Data Evaluation | 8 |
| 3.2.1 Data Recording | 8 |
| 3.2.2 Test Progression | 8 |
| 3.2.3 Testing Criteria | 8 |
| 3.2.4 Testing Data Reduction | 9 |
| 4 System Test Description | 9 |
| 4.1 Test Identifier | 9 |
| 4.1.1 Means of Control | 9 |
| 4.1.2 Input | 9 |
| 4.1.3 Expected Output | 10 |
| 4.1.4 Procedure | 10 |
| 4.1.5 Preparation | 10 |

Figure 2.3: Proposed V&V plan table of contents.

## 2.2.5 Design Specification

As for other documents, the design document serves three purposes: design, implementation and maintenance [75, p. 16]. The initial document is verified to ensure it provides a good start, then it is used for software creation, and later, when changes are needed, it is a reference for maintainers. The recommended approach to handle complexity in design is abstraction [114, p. 296]. For science, the inspiration for abstraction is the underlying mathematics.

The documentation should include a high level view of the software architecture, which divides the system into modules, and a low level view, which specifies the interfaces for the modules. A module is defined as a “work assignment given to a programmer or group of programmers” [94]. Wilson et al. advise modular design for scientific software [117], but are silent on the decomposition criterion. A good criterion is the principle of information hiding [93]. This principle supports design for change through the “secrets” of each module. As implied in Section 2.1, design for change is valuable for scientific software, where a certain amount of exploration is necessary.

The modular decomposition can be recorded in a Module Guide (MG) [94], which organizes the modules in a hierarchy by their secrets. Given his interest in embedded real time systems, the top-level decomposition from Parnas [94] includes a hardware hiding module. For scientific software on standard hardware, with serial algorithms, simplification is usually possible, since the virtualization of the hardware will typically not have to be directly implemented by the programmer, being generally available via libraries, such as `stdio.h` in C. Further simplifications are available in scientific software, by taking advantage of the Input => Calculate => Output design pattern mentioned in Section 2.1. This pattern implies the presence of an input format hiding module, an input parameter data structure hiding module and an output format hiding module [75]. The bulk of the difference between designs comes through the modules dealing with calculations. Typical calculation modules hide data structures, algorithms and the governing physics. The application of the Parnas approach to scientific software has been illustrated by applying it to the example of a mesh generator [111].

Figure 2.4 shows the proposed template for the MG document. The document begins with an explicit statement of the anticipated, or likely, changes. These anticipated changes guide the design. If a likely change is required, then ideally only one module will need to be re-implemented. The “Module Decomposition” section lists the modules, organized by a hierarchy of related secrets. The top level decomposition of the hierarchy consists of hardware hiding, behavior hiding and software decision hiding modules [94]. For each module the secret it encapsulates and the service it provides are listed. Care is taken that each module lists only one secret and that secrets are in the form of nouns, not verbs. The example modules listed in the section of Figure 2.4 are typical of scientific software. The “Traceability Matrix” section shows how the anticipated changes map to modules, and how the requirements from the SRS map to modules. Section 2.3.2 describes an example MG, along with the uses hierarchy between modules.

The modular decomposition advocated here has much in common with Object Oriented (OO) design, which also emphasizes encapsulation. However, care must be taken with overusing OO languages, since a significant performance penalty is possible using dynamic dispatch, especially in an inner loop. Operator overloading should also be used with care, since the operator semantics may change depending on the type of its operands.

The MG alone does not provide enough information. Each module’s interface needs to be designed and documented by showing the syntax and semantics of its access routines. This can be done in the Module Interface Specification (MIS) [75]. The MIS is less abstract than the architectural design. However, an MIS is still abstract, since it describes what the module will do, but not how to do it. The interfaces can be documented formally [68,111] or informally. An informal presentation would use natural language, together
