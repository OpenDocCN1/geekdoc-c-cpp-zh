
## 5 References

- [1] M. Liu. “What Makes IT Projects Succeeded?”, Keep Touch News Letter. http://www.csb.gov.hk/hkgcsb/en/183/183_5.html

- [2] Standish Group. “Chaos”, The Standish Group Report, (2014).

- [3] Y. Yang, F. Xia, W. Zhang, X. Xiao, Y. Li, X. Li. “Towards semantic requirement engineering”, in: Proceedings of the IEEE International Workshop on Semantic Computing and Systems (WSCS’08), Washington, DC, USA, 2008, pp. 67–71.

- [4] E. Hull, K. Jackson, D. Jeremy. “Requirements Engineering”, Springer-Verlag, 2005.

- [5] P. Grünbacher, A. Egyed, N. Medvidovic. “Refinement and evolution issues in bridging requirements and architecture – the CBSP approach”, in: Proceedings of the 1st International Workshop, From Software Requirements to Architectures (STRAW’01), 2001, pp. 42–47.

- [6] P. Grünbacher, A. Egyed, N. Medvidovic. “Reconciling software requirements and architectures with intermediate models”, Software and System Modeling, Vol. 3, No. 3, 235–253, 2006.

- [7] J. E. Robbins, D. F. Redmiles. “Software architecture critics in the Argo design environment”, Knowledge-Based Systems, Vol. 11, No. 1, 47–60, 1998.

- [8] Agustin Casamayor, Daniela Godoy, Marcelo Campo. “Functional grouping of natural language requirements for assistance in architectural software design”, Knowledge-Based Systems, Vol. 30, 78–86, June 2012. doi:10.1016/j.knosys.2011.12.009

- [9] D. Amyot, G. Mussbacher. “Bridging the requirements/design gap in dynamic systems with use case maps (UCMs)”, in: Proceedings of the 23rd International Conference on Software Engineering (ICSE’01), Toronto, Canada, 2001, pp. 743–744.

- [10] G. Mussbacher, D. Amyot, M. Weiss, “Visualizing early aspects with use case maps”, Transactions on Aspect-Oriented Software Development, vol. 3, Springer, pp. 105–143, 2007.

- [11] D. Amyot, A. Eberlein. “An Evaluation of Scenario Notations for Telecommunication Systems Development”, Proceedings of the Ninth International Conference on Telecommunication Systems (9ICTS), Mar. 2001.

- [12] R. J. A. Buhr. “Use case maps as architectural entities for complex systems”, IEEE Transactions on Software Engineering, Vol. 24, No. 12, 1131–1155, 1998.

- [13] Daniel Amyot. “On the Extension of UML with Use Case Maps Concepts”, 3rd International Conference on the Unified Modeling Language, York, UK, October 2000. Lecture Notes in Computer Science, No. 1939, pp. 16–31

- [14] Cyrille Dongmo, John Andrew van der Poll. “Addressing the Construction of Z and Object-Z with Use Case Maps (UCMs)”, International Journal of Software Engineering and Knowledge Engineering, Vol. 24, No. 2, 285–327, 2014.

- [15] R. R. Frigg. Models and representation: why structures are not enough. Measurement in Physics and Economics Project Discussion Paper Series, DP MEAS 25/02, London School of Economics (2002).

- [16] Sabah Al-Fedaghi. “Scrutinizing UML Activity Diagrams”, 17th International Conference on Information Systems Development (ISD2008), Paphos, Cyprus, August 25-27, 2008.

- [17] Sabah Al-Fedaghi. “Privacy as a Base for Confidentiality”, Presented at the Fourth Workshop on the Economics of Information Security, Harvard University, Cambridge, MA, 2005.

- [18] Sabah Al-Fedaghi. “Scrutinizing the Rule: Privacy Realization in HIPAA”, International Journal of Healthcare Information Systems and Informatics (IJHISI), Vol. 3, No. 2, 32-47, 2008.

- [19] Sabah Al-Fedaghi. “Conceptualizing Effects, and Uses of Information”, The Information Seeking in Context Conference (ISIC 2008), September 17-20, 2008, Vilnius, Lithuania.

- [20] Sabah Al-Fedaghi. “Awareness of Context and Privacy”, the American Society for Information Science & Technology (ASIS&T) Bulletin, Vol. 38, No. 2, 2011.

- [21] John Derrick, Eerke A. Boiten. “Refinement in Z and Object-Z”, Springer-Verlag London, 2014.

## Merging Software Specifications Focusing on Different System Boundaries

Lan Lin, Yufeng Xue  
Ball State University  
Department of Computer Science  
Muncie, IN 47396, USA  
{lilin, yxue2}@bsu.edu

## Abstract

Field application of sequence-based software specification has earlier identified the need to address complexity and scalability both theoretically and practically for larger and more complex applications. Previous strategies focus on a clean partitioning of system inputs as dictated by the application, which is not always easy or possible. In this paper we present a formal and systematic process and workflow to merge partial specification products that focus on different system boundaries. The subsets of inputs entailed in the partial work products may or may not interact (or communicate) with each other, as opposed to the previous clean decomposition. The new approach will prove useful and effective in field applications towards the construction of a complete system model that forms a basis for system level software specification, testing, and certification. We report five case studies (all the applications are from published literature) that we have performed to test out our new theory and implementation.

**Keywords:** rigorous software specification, sequence-based specification, requirements engineering, change management, Mealy machine

## 1 Introduction

Modern software development processes for safety- and mission-critical systems rely on rigorous methods for code development and testing to support dependability claims and assurance cases [15] that provide the justified and needed confidence. Sequence-based software specification [26, 28, 25], as a rigorous method for requirements analysis and specification development developed by the University of Tennessee Software Quality Research Laboratory (UTK SQR) in the 90's, derives a formal model of a software-intensive system from the original descriptions of functional requirements through a systematic and constructive sequence enumeration process. Since its inception it has been successfully applied to a variety of industry and government projects ranging from medical devices to automotive components to scientific instrumentation, to name a few [7, 6, 14, 27, 8, 28].

Field application of the method has identified one problem common to all aspects of computing: scalability. To reduce the specification to a manageable size, a human specifier has to clarify the extent to which inputs can be partitioned into subsets that do not interact (or communicate), and therefore, need not be enumerated together, as suggested by the application. However, this is not always easy or possible. This paper proposes a formal and systematic merging process and workflow with tool support, to overcome this limitation and combine specifications built on subsets of inputs that focus on different system boundaries. These subsets of inputs only need to cover but not necessarily partition the complete set of inputs; they may or may not have interactions with each other. The proposed workflow improves on current strategies that handle complexity and scalability, and will prove useful in field applications.

This paper is structured as follows. In Section 2 we introduce the sequence-based specification method. Section 3 elaborates the merging process and workflow with a symbolic example. In Section 4 we report five case studies in which we applied the merging process to the derivations of complete system specifications with our observations. Section 5 summarizes related work. Finally, Section 6 concludes the paper.

## 2 Sequence-based software specification

Sequence-based software specification [26, 28, 25] is a rigorous method that systematically converts ordinary functional requirements of software to a precise specification. The specification automatically translates to a formal system model for both development and testing.

To apply the method, one first identifies a system boundary that defines what is inside and outside the software-intensive system. This usually consists of a list of *interfaces* between the system and the *environment* of the software. From the interfaces one further collects stimuli (inputs) and responses (outputs). *Stimuli* refer to events (inputs, interrupts, invocations) in the environment that can affect system behavior. *Responses* refer to system behaviors observable in the environment. Then one explicitly *enumerates* finite stimulus sequences (representing scenarios of use), first in increasing order of length, and within the same length lexicographically. The sequence enumeration process is guided by a few rules.

As an example let us consider a simple industrial “cooker” [2]. Requirements for the cooker controller are collected in Table 1, with each sentence numbered (tagged) for easy reference. The last three requirements whose tags begin with “D” correspond to derived requirements not originally given but identified in the specification process. We further identify all stimuli and responses in Table 2. Notice the last two responses introduced by the theory: the *null* response (denoted 0) representing no observable behavior across the system boundary (the software may only have an internal state update), and the *illegal* response (denoted \(\omega\)) representing a sequence of inputs not practically realizable (an instance of this is the power-on event being placed after other inputs in the sequence).

Table 3 shows a sequence enumeration of the cooker controller up to Length 3. We start with the empty sequence \(\lambda\), and proceed from Length \(n\) to Length \(n+1\) sequences (\(n\) is a non-negative integer). Within the same length we enumerate sequences in lexicographical order. For each enumerated sequence the human specifier makes two decisions based on the requirements:

- 1. They identify a unique response for the most current stimulus given the complete stimulus history. For instance, the sequence SG corresponds to: software started, followed by a pressure good reading. By Requirements 1, 2, 3, and 5, the valve should be functioned first and closed, hence the response “cv”: A sequence is illegal if its mapped response is \(\omega\), otherwise, it is *legal*.

- 2. They consider if the sequence takes the system to the same situation that has been encountered and explored by a previously enumerated sequence. If so they note the previous sequence in the “Equivalence” column, and treat the later sequence as *reduced* to the earlier sequence. The two sequences are called *Mealy equivalent* as they correspond to the same state when the system is modeled as a Mealy machine. For instance, the sequence SO corresponds to: software started and then turned off. This takes the system to the same situation as the empty sequence as in both cases software is not started yet, hence SO is reduced to \(\lambda\). From this

| Tag | Requirement |
|-----|-------------|
| 0 | Consider an industrial “cooker” that is subject to various factors (external heat, internal chemical reactions, etc.) that change the pressure in the cooker. A control unit attempts to keep the pressure near a specific set point by opening and closing a pressure release valve and turning a compressor on and off, according to the following rules. |
| 1 | When started, the controller does not know the status of the valve or compressor, and there is no hardware capability to poll their status. |
| 2 | Only one output signal can be sent per input signal. |
| 3 | If both the valve and the compressor appear to need changes at the same time, since only one signal can be sent, function the valve first. |
| 4 | If the input signal says the pressure is Low, then the valve should be closed and the compressor on. |
| 5 | If the input signal says the pressure is Good, then the valve should be closed and the compressor off. |
| 6 | If the input signal says the pressure is High, then the valve should be open and the compressor off. |
| 7 | When turned off, the controller does not have time to generate any output signal. |
| D1 | Sequences with stimuli prior to system initialization are illegal by system definition. |
| D2 | When started, the controller does not produce any externally observable response across the system boundary. |
| D3 | Once started, the system cannot be started again without being turned off first. |

| Stimulus / Response | Short Name | Description | Requirement Trace |
|---------------------|------------|-------------|-------------------|
| Stimulus | S | Started | 1 |
| Stimulus | L | Pressure low | 4 |
| Stimulus | G | Pressure good | 5 |
| Stimulus | H | Pressure high | 6 |
| Stimulus | O | Turned off | 7 |
| Response | ov | Open valve | 0 |
| Response | cv | Close valve | 0 |
| Response | co | Compressor on | 0 |
| Response | cf | Compressor off | 0 |
| Response | 0 | Null | Method |
| Response | \(\omega\) | Illegal | Method |
