
is used throughout the life cycle, that is, for each of the workflows. In larger organizations there are specialized teams; the requirements workflow of a product will be handled by a requirements team, the analysis workflow by an analysis team, and so on.

## 10.6 Cost-Benefit Analysis

One way of determining whether a possible course of action would be profitable is to compare estimated future benefits against projected future costs. This is termed cost-benefit analysis.

Cost-benefit analysis is a fundamental technique in deciding whether a client should computerize his or her business, and if so, in what way. The costs and benefits of various alternative strategies are compared. For each possible strategy, the costs and benefits are computed, and the one for which the difference between benefits and costs is the largest is selected as the optimal strategy.

## 10.7 Metrics

Without measurements (or metrics), there is no way to detect problems early in the software process, before they get out of hand. Accordingly, during software development and maintenance we continually take measurements.

There are five fundamental metrics, each of which must be measured and monitored for each workflow:

- 1. Size (in lines of code or, better, in a more meaningful metric, such as those of Section 9.2.1).
- 2. Cost (in dollars).
- 3. Duration (in months).
- 4. Effort (in person-months).
- 5. Quality (number of faults detected).

Metrics serve as an early warning system for potential problems. Management uses the fundamental metrics to identify problems, such as high fault rates during the design workflow or code output that is well below the industry average. More specialized metrics can then be utilized to analyze these problems in greater depth.

## 10.8 CASE

The term CASE is an acronym that stands for computer-aided software engineering, that is, software that assists with software development and maintenance.

The simplest form of CASE is the software tool, a product that assists in just one aspect of the production of software. Examples include: a tool that draws UML diagrams; a data dictionary, a computerized list of all items defined within a product; a report generator, which generates the code needed for producing a report; and a screen generator, which assists the software developer in producing the code for a data capture screen.

A CASE workbench is a collection of tools that together support one or two activities. One example is a requirements, analysis, and design workbench that incorporates a UML diagram tool and a consistency checker; another is a project management workbench that is used in every workflow. Finally, a CASE environment supports the complete software process.

## 10.9 Versions and Configurations

Whenever an artifact is changed, whether during development or maintenance, there will be two versions of the artifact: the old version and the new version. Because a product is composed of code artifacts, there will also be two or more versions of each of the component artifacts that have been changed. Because the new version of an artifact may be less correct than the previous version, it is necessary to keep all versions of all artifacts; a CASE tool that does this is called a version control tool.

The set of specific versions of each artifact from which a given version of the complete product is built is called the configuration of that version of the product. A configuration-control tool can handle problems caused by development and maintenance by teams, in particular, when more than one person attempts to change the same artifact. A key concept is a baseline, a configuration of all the artifacts in the product. After each group of changes has been made to the artifacts, a new baseline is attained.

If a software organization does not wish to purchase a complete configuration-control tool, then, at the very least, a version-control tool must be used in conjunction with a build tool, that is, a tool that assists in selecting the correct version of each compiled-code artifact to be linked to form a specific version of the product. Build tools, such as make, have been incorporated into a wide variety of programming environments.

## 10.10 Testing Terminology

A fault is injected into a software product when a human makes a mistake. A failure is the observed incorrect behavior of the software product as a consequence of a fault, and the error is the amount by which a result is incorrect. The word defect is a generic term for a fault, failure, or error.

The quality of software is the extent to which the product satisfies its specifications. Within a software organization, the primary task of the software quality assurance (SQA) group is to test that the developers' product is correct.

## 10.11 Execution-Based and Non-Execution-Based Testing

There are two basic forms of testing: execution-based testing (running test cases), and non-execution-based testing (carefully reading through an artifact). In a review (a less formal walkthrough or a more formal inspection), a team of software professionals with a broad range of skills painstakingly checks through a document, such as a specification document, a design document, or a code artifact.

Clearly, non-execution-based testing has to be used when testing artifacts of the requirements, analysis, and design workflows; execution-based testing can be applied only to the code of the implementation workflow. Surprisingly, non-execution-based testing of code (code review) has been shown to be as effective as execution-based testing (running test cases).

## 10.12 Modularity

A module is a lexically contiguous sequence of program statements, bounded by boundary elements, having an aggregate identifier. An example of boundary elements is { . } pairs in C++ or Java. Procedures and functions of the classical paradigm are modules. In the object-oriented paradigm, an object is a module and so is a method within an object. A design objective is to ensure that the **coupling** (degree of interaction between two modules) is as low as possible. Ideally, we would like the entire product to exhibit only **data coupling**, that is, every argument is either a simple argument or a data structure for which all elements are used by the called module. Furthermore, we want the **cohesion** (degree of interaction within a module) to be as high as possible.

Furthermore, we wish to maximize **information hiding**, that is, ensuring that implementation details are not visible outside the module in which they are declared; in the object-oriented paradigm, this can be achieved by careful use of the **private** and **protected** visibility modifiers.

## 10.13 Reuse

Reuse refers to using components of one product to facilitate the development of a different product with a different functionality. A reusable component need not necessarily be a module, a class, or a code fragment—it could be a design, a part of a manual, a set of test data, a contract, or a duration and cost estimate.

The reason why reuse is so important is that it takes time (= money) to specify, design, implement, test, and document a software component. If a component is reused, it will be necessary to retest the component in its new context, but the other tasks need not be repeated.

## 10.14 Software Project Management Plan

A **software project management plan** has three main components: the work to be done, the resources with which to do it, and the money to pay for it all. The major resources required are the people who will develop the software, the hardware on which the software is run, and the support software such as operating systems, text editors, and version control software.

Use of resources varies with time. Consequently, the software project management plan is a function of time.

The work to be done falls into two categories. First is work that continues throughout the project and does not relate to any specific workflow of software development. Such work is termed a project function. Examples are project management and quality control.

Second is work that relates to a specific workflow in the development of the product, such work is termed an activity or a task. An activity is a major unit of work that has precise beginning and ending dates; consumes resources, such as computer time or person-days; and results in work products, such as a budget, design documents, schedules, source code, or a user's manual. An activity, in turn, comprises a set of tasks, a task being the smallest unit of work subject to management accountability. There are therefore three kinds of work in a software project management plan: project functions carried on throughout the project, activities (major units of work), and tasks (minor units of work).

A critical aspect of the plan concerns completion of work products. The date on which a work product is deemed completed is termed a milestone. To determine whether a work product indeed has reached a milestone, it must first pass a series of reviews performed by fellow team members, management, or the client. A typical milestone is the date on which the design is completed and passes review. Once a work product has been reviewed and agreed on, it becomes a baseline and can be changed only through formal procedures.

In reality, there is more to a work product than merely the product itself. A work package defines not just the work product but also the staffing requirements, duration, resources, name of the responsible individual, and acceptance criteria for the work product. Money, of course is a vital component of the plan. A detailed budget must be worked out and the money allocated, as a function of time, to the project functions and activities. Key components of the plan include the cost estimate and duration estimate.

## Chapter Review

This chapter contains a summary of material on theory versus practice of software development (Section 10.1); iteration and incrementation (Section 10.2); the Unified Process (Section 10.3); workflows (Section 10.4); teams (Section 10.5); cost-benefit analysis (Section 10.6); metrics (Section 10.7); CASE (Section 10.8); versions and configurations (Section 10.9); testing terminology (Section 10.10); execution-based and non-execution-based testing (Section 10.11); modularity (Section 10.12); reuse (Section 10.13); and the software project management (Section 10.14).

## Key Terms

| activity 311 | cost estimate 311 | fault 309 |
| --- | --- | --- |
| analysis workflow 303, 307 | cost-benefit analysis 308 | implementation workflow 303, 307 |
| baseline 309 | coupling 310 | incrementation 303 |
| build tool 309 | data coupling 310 | information hiding 310 |
| CASE 308 | data dictionary 308 | inspection 309 |
| cohesion 310 | defect 309 | iteration 303 |
| computer-aided software engineering 308 | design workflow 303, 307 | iterative-and-incremental life-cycle model 303 |
| configuration 309 | duration estimate 311 | life cycle 301 |
| configuration-control tool 309 | environment 309 | life-cycle model 301 |
| core workflows 303 | error 309 | |
| | failure 309 | |
