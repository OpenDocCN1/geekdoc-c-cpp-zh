
![](img/c6b1bfa9df48bd78e0ae00d345623c12_33_0.png)

The Decision Table (DT) for organizational employees helps in making decisions regarding salaries. DTs are two-dimensional and composed of rows and columns. Each of the columns defines the conditions and actions of the rules. Decision tables represent a list of causes (conditions) and effects (actions) in a matrix, where each column represents a unique rule. The purpose is to structure the logic for a specific specification feature. It is possible to add new rows to a decision table and fill in its cells to create new rules. When the rules are executed, if the conditions are met, the actions in that column are performed. One can also add preconditions that apply to all the rules.

real-time behavior. Real-time systems respond to changes in their input, and also to events that occur over time with system appearing as if several different processors from one instance of time to another. The process model alone fails to express this type of action. Therefore, FSM combined with the process model is suited to modeling the change in state behavior due to internal or external events.

Continuous Machines (CMs) or Analog Machines (AMs) are capable of processing continuous-valued inputs, outputs, and internal elements. CMs are also able to receive and produce discrete-signal values. PSECs represent continuous machines in the requirements model.

On the contrary, FSMs can only process discrete signals. Control specifications (CSPECs) are represented by FSMs. There are two categories of FSMs.

- 1) Combinational Machine (CM) ~ Combinational Machines have no memory. As a result, CM cannot hold or represent the past states. It is capable of representing only the present states.
- 2) Sequential Machine (SM) ~ SM has Memory. As a result, SM is capable of representing both the past and the present states. SM requires a wide variety of tools to show the state transitions. These include, but are not limited to, STD, DT, DM, PAT, etc.

## 5.6 Process Activation Table (PAT) in RTRE

Decision Tables (DTs) that are used to activate processes are called Process Activation Tables (PATs). Following represents a CSPEC containing both PAT and DT.

![](img/c6b1bfa9df48bd78e0ae00d345623c12_33_1.png)

## 5.5 Decision Table (DT) and Decision Matrix (DM) in RTRE

DTs and DMs are often used in RTRE for structured analysis. An example follows:

![](img/c6b1bfa9df48bd78e0ae00d345623c12_33_2.png)

## 5.7 STDs & DTs In RTRE

Following figure illustrates CFD/DFD (left diagram) and transitions among states due to the event triggering (right diagram).

![](img/c6b1bfa9df48bd78e0ae00d345623c12_33_3.png)

Fig. 13 is representative of CFD/DFD (left diagram) and the decisions taken due to different combinations of the occurring events (right diagram).

Sometimes DFD and CFD are combined in CSPEC to represent CSPEC as the STD. Fig. 14 is representative of this scenario.

![](img/c6b1bfa9df48bd78e0ae00d345623c12_34_0.png)

![](img/c6b1bfa9df48bd78e0ae00d345623c12_34_1.png)

## 6. Conclusion

State Transition Diagram is only suited for a limited number of states. Alternative representations used with large number of states are State Transition Matrix (STM) and State Transition Table (STT). Control Specifications (CSPECs) consists of FSMs, which map control inputs to control outputs. CSPEC combines both Combinational and Sequential Machines. Block diagram in Fig. 15 is representative of this scenario. A general real-time system model involves associating
![](img/c6b1bfa9df48bd78e0ae00d345623c12_34_2.png)
processes with sensors for data input, and actuators for data output, which are sent as control signals. Real-time System architecture is usually designed as a number of concurrent processes. Real-time system specification involves System Requirement (SR), representing the Logical Configuration of software, and System Architecture (SA), representing the Physical Configuration of software. Both SR and SA are required to be developed in parallel.

After incorporating different components in the Software Design Template (SDT) for Cruise Controller, following Fig. 16 is the complete software architecture.

![](img/c6b1bfa9df48bd78e0ae00d345623c12_34_3.png)

System functionalities are either partitioned to hardware or to software. Design decisions are made based on System Requirements. Hardware implementation delivers better timing performance compared to the software counterpart. However, functional implementation with Hardware incurs higher costs, potentially longer development time, and less flexibility for accommodating any future changes.

Due to functional requirements, sometimes RTS may not be implemented using the Object-oriented Approach. Real-Time Requirements Engineering (RTRE) is wide. There are still unexplored avenues in this engineering domain. We tried to represent a few of the useful tools and techniques from the RTRE paradigm in connection to modern real-time systems. In future, we plan to incorporate RTRE, and the Structured Approach discussed in this paper for a realistic Patient Monitoring System (PMS) at hospitals, and also to an Online Registration Control System (ORCS) for a self-sustained small academic institution.

## References

- [1] Derek J. Hatley and Imtiaz A. Pirbhai. Strategies for Real-Time System Specification. New York, United States of America: Dorset House Publishing, 1987.
- [2] Derek J. Hatley, Peter Hruschka and Imtiaz A. Pirbhai. A Pirbhai, Process for System Architecture and Requirements Engineering. New York, United States of America: Dorset House Publishing, 2000.
- [3] Ian Sommerville. Software Engineering. New Jersey, United States of America: Pearson Education, 2007.
- [4] John R. Cameron. JSP & JSD: The Jackson Approach to Software Development. Maryland, United States of America: IEEE Computer Society Press, 1983.
- [5] Sommerville. Software Engineering - A Practitioner’s Approach, 5th ed. New York, United States of America: McGraw-Hill Higher Education, 2001.
- [6] Sebastian Altmeyer, Roeland Douma, Will Lunniss, and Robert I. Davis. “On the effectiveness of cache partitioning in hard real-time systems.” Real-Time Systems, vol. 52, pp. 598-643, Jan. 2016.

## Which Roles Ontologies play on Software Requirements Engineering? A Systematic Review

J. Valaski, S. Reinehr, and A. Malucelli

joselaine.valaski@pucpr.br, sheila.reinehr@pucpr.br, malu@ppgia.pucpr.br

PPGIA, Pontifícia Universidade Católica do Paraná, Curitiba, Paraná, Brazil

Abstract - One of the main goals of Software Requirements Engineering is to understand customers' needs. However, some of the main flaws of Requirements Engineering are the lack of a common vocabulary, communications difficulty among stakeholders and the lack of domain comprehension of the problem domain in order to solve it. Ontologies have played a highly versatile role in the solution of these issues. The aim of this paper is to present a systematic review, identifying which roles ontologies play on Software Requirements Engineering. This systematic review has identified 2407 distinct papers. Using the application of exclusion criteria, 60 papers have remained and were analyzed.

Keywords: Ontology, Requirements Engineering, Software Requirements Engineering, Systematic Review.

## 1. INTRODUCTION

The Software Requirements Engineering (SRE) provides the appropriate mechanisms to understand customers' needs [1]. SRE can be defined as an iterative process of discovery and analysis with the purpose of producing a clear, complete and consistent set of requirements for software [2][3]. The initial result of the SRE process consists of several not very clear views whereas the final result consists of a complete specification of the system, formally represented [4].

In the early stages of SRE, the system to be developed is often inaccurate and inconsistent [5]. The lack of understanding of the business by the requirements' engineers and the communication breakdowns among the specialists in the business and computing areas cause the quality of information [6]. Furthermore, the lack of consensus regarding the use of terms in the organization can lead to different meanings [7]. Considering these matters, some of the main needs during the development of software are: the use of a common language, aiding the comprehension of information obtained from different sources [8]; a broad understanding of the domain; a conceptual model that uses a common vocabulary to facilitate the discussion; and the construction of a sufficiently clear and unambiguous specification. Ontologies have been an important resource to satisfy these and other needs that result from problems related to SRE.

The application of ontologies in SRE can be motivated by different objectives: common shared vocabulary [9]; reuse and structuring of knowledge [10]; understanding the problem domain [11]; analysis of the expressivity of the language [12]; the closest possible representation of the problem to the real world [13]; and better communication among specialists from different domains [14]. Ontologies play an important and diverse role when it comes to handling problems in SRE. The aim of this study is to understand in a broader view what the roles of ontologies are on the SRE. It can be found in the literature some studies about the application of ontologies on SRE [15][16]. However, this review has found distinct proposals and answers that increase the understanding of the use of ontologies on SRE.

The remainder of this paper is organized as follows. Section 2 presents the main concepts discussed in this work. Section 3 shows the steps taken during the systematic review. Section 4 presents and discusses the results. Section 5 brings the paper to a close.

## 2. THEORETICAL BACKGROUND

In this section, the definitions and objectives of the two main concepts involved in this systematic review are discussed: SRE and Ontology.

### 2.1. Software Requirements Engineering

The development process of a requirements specification is known as SRE. However, there is no single definition of SRE. Poh [17] discusses the SRE in four main tasks: Elicitation, Negotiation, Specification & Documentation and Verification & Validation of requirements. The SWEBOK [18], the guide to a Software Engineering Body of Knowledge, discusses the SRE in knowledge areas and presents the following topics related to the SRE area: Software Requirements Fundamentals, Requirements Process, Requirements Elicitation, Requirements Analysis, Requirements Specification, Requirements Validation, Practical Considerations. On the other hand, Kotonya and Sommerville [19] state that most Requirements Engineering process can be described by the activities: Requirements Elicitation, Requirements Analysis and Negotiation, Requirements Documentation and Requirements Validation.

As it is a process that occurs during the initial phases of software development, communication among those involved are informal, and the use of natural language is common. Therefore, some of the recurring problems in this process are: the lack of a commonly used vocabulary, the lack of understanding of the problem domain and the difficulty in communication among those involved. In this context,
