
metric 308
milestone 311
Miller's Law 303
mistake 309
model 306
money 311
moving-target problem 302
project function 311
project management workbench 309
quality 309
report generator 308
requirements workflow 303, 307
requirements, analysis, and design workbench 309
resources 310
reuse 310
review 309
reviews 311
screen generator 308
software project management plan 310
software quality assurance (SQA) 309
stepwise refinement 303
task 311
team 307
test workflow 303, 307
tool 308
Unified Modeling Language (UML) 306
Unified Process 306
versions 309
version control tool 309
walkthrough 309
waterfall life-cycle model 301
work 311
work package 311
work product 311
workbench 309
workflow 303

## Problems

- 10.1 Distinguish between a life cycle and a life-cycle model.
- 10.2 Why is the moving target problem so prevalent?
- 10.3 Distinguish between iteration and incrementation.
- 10.4 What are the five core workflows of the iterative-and-incremental life-cycle model?
- 10.5 What is the aim of each of the five core workflows?
- 10.6 Distinguish between the Unified Process and the Unified Modeling Language.
- 10.7 In the software engineering context, what is meant by a model?
- 10.8 Why are most software products developed by teams?
- 10.9 What is meant by cost–benefit analysis?
- 10.10 List the five fundamental metrics of the software process.
- 10.11 Distinguish between a CASE tool, a CASE workbench, and a CASE environment.
- 10.12 Distinguish between a version and a configuration.
- 10.13 Distinguish between a mistake, a fault, a failure, an error, and a defect.
- 10.14 What is meant by software quality?
- 10.15 Distinguish between execution-based and non-execution-based testing.
- 10.16 Distinguish between coupling and cohesion.
- 10.17 Define reuse.
- 10.18 What are the three main components of a software project management plan?

## Chapter 11

## Requirements

### Learning Objectives

After studying this chapter, you should be able to

- Perform the requirements workflow.
- Draw up the initial business model.
- Draw up the requirements.
- Construct a rapid prototype.

The chances of a product being developed on time and within budget are somewhat slim unless the members of the software development team agree on what the software product is to do. The first step in achieving this unanimity is to analyze the client’s current situation as precisely as possible. For example, it is inadequate to say, “The client needs a computer-aided design system because they claim their manual design system is lousy.” Unless the development team knows exactly what is wrong with the current manual system, there is a high probability that aspects of the new computerized system will be equally “lousy.” Similarly, if a personal computer manufacturer is contemplating development of a new operating system, the first step is to evaluate the firm’s current operating system and analyze carefully exactly why it is unsatisfactory. To take an extreme example, it is vital to know whether the problem exists only in the mind of the sales manager who blames the operating system for poor sales, or whether users of the operating system are thoroughly disenchanted with its functionality and reliability. Only after a clear picture of the present situation has been gained can the team attempt to answer the critical question, What must the new product be able to do? The process of answering this question is the primary objective of the requirements workflow.

### 11.1 Determining What the Client Needs

A commonly held misconception is that, during the requirements workflow, the developers must determine what software the client wants. On the contrary, the real objective of the requirements workflow is to determine what software the client needs. One problem is that

S. I. Hayakawa (1906–1992), U.S. Senator from California, once told a group of reporters, “I know you believe you understood what you think I said, but I am not sure you realize that what you heard is not what I mean.” This excuse applies equally well to the issue of requirements analysis. The software engineers hear their client’s requests, but what they hear is not what the client should be saying. That quotation has been wrongly attributed to former U.S. presidential candidate George Romney (1907–1995) who once announced at a press conference, “I didn’t say that I didn’t say it. I said that I didn’t say I said it. I want to make that very clear.” Romney’s “clarification” highlights another challenge of requirements analysis—it is easy to misunderstand what the client says.

many clients do not know what they need. Furthermore, even a client who has a good idea of what is needed may have difficulty in accurately conveying these ideas to the developers because most clients are less computer literate than the members of the development team. (For more insight into this issue, see Just in Case You Wanted to Know Box 11.1.)

Another problem is that the client may not appreciate what is going on in his or her own organization. For example, it is no use for a client to ask for a faster software product when the real reason why the current software product has such a long response time is that the database is badly designed. What needs to be done is reengineering and improve the way that data are stored in the current software product, otherwise a new software product will be just as slow. Or, if the client operates an unprofitable chain of retail stores, the client may ask for a financial management information system that reflects such items as sales, salaries, accounts payable, and accounts receivable. Such an information system will be of little use if the real reason for the losses is shrinkage (shoplifting and theft by employees). If that is the case, then a stock control system rather than a financial management information system is required.

At first sight, determining what the client needs is straightforward—the members of the development team simply ask him or her. However, there are two reasons why this direct approach usually does not work very well.

First, as has just been stated, the client may not appreciate what is going on in his or her own organization. But the major reason why a client so often asks for the wrong software product is that software is complex. It is difficult enough for a software engineer to visualize a software product and its functionality—the problem is far worse for the client, who usually is not an expert in software engineering.

Without the assistance of a skilled software development team, the client may be a poor source of information regarding what needs to be developed. On the other hand, unless there is face-to-face communication with the client, there is no way of finding out what really is needed.

The classical attempt at solving this challenge is described in Section 11.12. The object-oriented approach to obtain initial information from the client and future users of the target product and to use this initial information as an input to the requirements workflow of the Unified Process [Jacobson, Booch, and Rumbaugh, 1999]. This is described in Section 11.2.

### 11.2 Overview of the Requirements Workflow

The overall aim of the requirements workflow is for the development organization to determine the client’s needs. The first step toward this goal is to gain an understanding of the application domain (or domain, for short), that is, the specific environment in which the target product is to operate. The domain could be banking, space exploration, automobile manufacturing, or telemetry. Once the members of the development team understand the domain to a sufficient depth, they can build a business model, that is, use UML diagrams to describe the client's business processes. The business model is used to determine what the client's initial requirements are. Then iteration is applied.

In other words, the starting point is an initial understanding of the domain. This information is used to build the initial business model. The initial business model is utilized to draw up an initial set of the client's requirements. Then, in the light of what has been learned about the client's requirements, a deeper understanding of the domain is gained; and this knowledge is utilized in turn to refine the business model and hence the client's requirements. This iteration continues until the team is satisfied with the set of requirements. At this point, the iteration stops.

The term **requirements engineering** is sometimes used to describe what is performed during the requirements workflow. The process of discovering the client's requirements is termed **requirements elicitation** (or **requirements capture**). Once the initial set of requirements has been drawn up, the process of refining and extending them is termed **requirements analysis**.

We now examine each of these steps in detail.

### 11.3 Understanding the Domain

To elicit the client's needs, the members of the requirements team must be familiar with the application domain, that is, the general area in which the target product is to be used. For example, it is not easy to ask meaningful questions of a banker or a neurosurgeon without first acquiring some familiarity with banking or neurosurgery. Therefore, an initial task of each member of the requirements analysis team is to acquire familiarity with the application domain, unless he or she already has experience in that general area. It is particularly important to use correct terminology when communicating with the client and potential users of the target software. After all, it is hard to be taken seriously by a person working in a specific domain unless the interviewer uses the nomenclature appropriate for that domain. More important, use of an inappropriate word may lead to a misunderstanding, eventually resulting in a faulty product being delivered. The same problem can arise if the members of the requirements team do not understand the subtleties of the terminology of the domain. For example, to a layperson words like *brace, beam, girder,* and *strut* may appear to be synonyms, but to a civil engineer they are distinct terms. If a developer does not appear that a civil engineer is using these four terms in a precise way and if the civil engineer assumes that the developer is familiar with the distinctions among the terms, the developer may treat the four terms as equivalent; the resulting computer-aided bridge design software may contain faults that result in a bridge collapsing. Computer professionals hope that the output of every program will be scrutinized carefully by a human before decisions are made based on that program, but the growing popular faith in computers means that is distinctly unwise to rely on the likelihood of such a check being made. So, it is by no means far-fetched that a misunderstanding in terminology could lead to the software developers being sued for negligence.

One way to address the problem with terminology is to construct a **glossary**, a list of technical words used in the domain, together with their meanings. The initial entries are inserted into the glossary while the team members are busy learning as much as they can
