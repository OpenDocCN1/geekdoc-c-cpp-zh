![](bbox=[0.08, 0.08, 0.48, 0.39])

Figure 3. The relationship between AIC and quality attributes

Regardless of the methodology he uses to build the system, the architect should know the goals of the system, understand ASR (Architecture Significant Requirement), and choose the important design decisions to put them into the process of building the architecture.

Important definitions that appear in this cycle are:

# **ASR and Architecture Design Decisions (ADD).**

**ASR** can be defined as a set of requirements for a software system which drive the architectural design; that are why they are significant. Means that these requirements have a deep effect on the architecture of the system. There are many techniques for gathering requirements from the stakeholders; for example, object oriented analysis uses use-case and its scenarios [10, 1]. Furthermore, ASR can be gathered by understanding the business goals because quality attribute requirements can often be derived from business goals

Any technique used to extract ASR should be helpful to record them in one place so that that can be reviewed, referenced, used to justify design decisions, and revised over time if changes are to be made on the system [1].

**ADD** can be defined as a set of decisions and considered alternatives that directly influence the design of software architecture. The important thing is that these decisions are achieved through set of reputations which ultimately affect building a system of high quality.

ADD is positioned in the first step of architectural activities, but these decisions are modified through these activities until they are appropriate.

These two important concepts are used by the architect through architectural activities. These activities, which are shown in figure 4, include:

+   - Architectural analysis

This is the first step of the cycle which defines the problem of the system and models the user's requirements for the system to do.

+   - Architectural synthesis

This step is the core of the cycle; it processes the ASR and finds new requirements that influence the architecture. The main advantage of this step is moving the requirements from the problem space to the solution space.

+   - Architectural evaluation

This activity ensures that the architecture is according to the ASR that are proposed and that it certainly achieves the specific goal the system is built upon. This must be the basic part of every development methodology because it certainly has many advantages of which the most important is to validate the functional and quality attribute requirements. Another important advantage is to improve the architecture. One important technique that is used to evaluate the architecture is ATAM (Architecture Tradeoff Analysis Method); it is the best known scenario-based assessment method. The main purpose of this technique is to assess the consequences of architectural decisions according to the business goals and quality attribute requirements. This paper did not go in details with this technique; first because the evaluation is not the core and second because there are variety of techniques for performing architecture evaluation, and each has a different cost and provides different information. However, according to this paper, ATAM is the most appropriate technique.