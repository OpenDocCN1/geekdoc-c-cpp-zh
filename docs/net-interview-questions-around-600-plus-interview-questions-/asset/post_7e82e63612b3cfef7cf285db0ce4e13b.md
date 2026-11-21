
## (A) Explain the different elements of a Use Case?

![](img/2f7f6d57daf7bad0a388e880ce82d059_225_0.png)

Figure 11.9: Different Elements of Use Case

- **Package**: It logically groups elements of a UML model.
- **Use Case**: It represents a set of events.
- **Actor**: Role played by an outside object.
- **Interface**: It specifies the external operations of a class, component, package, or other element without specifying internal structure.
- **Communication**: How an actor communicates. Dependency shows relationship between two elements.
- **Extends**: Indicates that elements are in a parent-child relationship where one element inherits another element's behavior.
- **Uses**: Here one element uses another element's behavior. The main difference between Extends and Uses is an "is-a" and "has-a" relationship. "Is-a" relationship defines a child-parent relationship.
- **System boundary**: Indicates the system boundary of a Use Case.
- **2-Element Constraint**: It shows a constraint on two classes or associations.
- **OR constraint**: It shows an OR constraint on two classes or associations.

**Twist**: What is the difference between Activity and sequence diagrams?

Example “XYZ” is a child of “PQR”. “Has a” relationship defines an aggregation relationship that “XYZ” has a “BLUE SHIRT”.

## 12

## Project Management

> Note: This topic is meant specially for .NET programmers who are looking for better positions rather than simple programmer jobs. Project management is not everybody's cup of tea. I have seen 10-year good decent technical guys do not get this position easily. But street-smart programmers with average technical skills do really well. How much ever I try to cover this topic in this book... it has so many variations that it's really difficult to predict every scenario of project management. But definitely I will try to cover the basics by which you can at least get a feel of what is asked.

### (B) What is project management?

Applying knowledge, skills, tools, and techniques in a project and delivering project deliverables is a short definition of project management. It's basically managing project time, cost, and scope.

### (A) Is spending in IT projects constant throughout the project?

> Note: It's a tricky question to know how much depth you have regarding costing of projects.

Normally in the initial stage of projects (requirement and design phase), the cost is very low (as you need maximum business analysts and architects), but as the project proceeds, the cost factor starts increasing. The cost is maximum in the coding phase (this is where you require programmers, project leads, and project managers). Later, when the project is in the testing and acceptance phase, cost is lower as we will need only one or two programmers for removing bugs, rather than the whole team.

![](img/2f7f6d57daf7bad0a388e880ce82d059_228_0.png)

Figure 12.1: Graph showing cost variation in project.

### (B) Who is a stakeholder?

A stakeholder is anyone who has something to gain or lose as a result of the completion or failure of this project or phase.

> Note: It's not only the end customer who is a stakeholder. Project managers, project leads, even programmers, testing department, etc. are stakeholders of the project. So during project management interviews, whenever you refer to stakeholders, be clear about the terminology.

### (B) Can you explain project life cycle?

**Twist**: How many phases are there in a software project?

There are five stages of any project: initiating, planning, executing, controlling, and closeout. These are general phases and change according to domain. For example, when writing a book, I will have the following mappings: initiating (contracting publishers, getting copyright, etc.), planning (Table of contents of the book, number of chapters, tools to use, chapter-wise deadlines, etc.), executing (actually writing the book), controlling (proofreading, language checks, page alignment, etc.), and closeout (finally printing the book and placing it on the shelf for sale). So this classification is at a very broad level; for software development, the above figure shows the mapping.

![](img/2f7f6d57daf7bad0a388e880ce82d059_229_0.png)

Figure 12.2: Life cycle of a project

During software project management interviews, the expected answer is requirement phase, design phase, coding phase, testing phase, and project closure. But you can impress with the answer by giving a general answer and then showing the mapping.

### (B) Are risks constant throughout the project?

> Never say that risk is high throughout the project.

Risk is high at the start of projects, but by proper POC (Proof of Concept), risk is brought under control. Good project managers always have a proper risk mitigation plan at the start of the project. As the project continues, risks are eliminated one by one, thus bringing down the risk.

![](img/2f7f6d57daf7bad0a388e880ce82d059_230_0.png)

### (A) Can you explain different software development life cycles?

Note: This question is asked to test whether, as a project manager, you have knowledge of all project life cycles. In PMP (Project Management Plan), you have to specify which software development model you will follow. Definitely, depending on the client and project scenarios, it is the project manager's responsibility to choose a development cycle.

SDLC (System Development Life Cycle) is the overall process of developing information systems through a multi-stage process, from investigation of initial requirements through analysis, design, implementation, and maintenance. The days are gone when one COBOL programmer used to analyze, test, and implement software systems. Systems have become complex, with huge teams involved: architects, analysts, programmers, testers, users, etc. To manage this, a number of SDLC models have been created.

Following are popular models:

- Waterfall Model
- Spiral Model
- Build and Fix Model
- Rapid Prototyping Model
- Incremental Model

In this section, we will go into depth on different SDLC models.

### Waterfall Model

This is the oldest model. It has a sequence of stages; the output of one stage becomes the input of another.

Following are the stages in the Waterfall model:

- **System Requirement**: This is the initial stage of the project where end-user requirements are gathered and documented.
- **System Design**: In this stage, detailed requirements, screen layout, business rules, process diagrams, pseudo-code, and other documentation are prepared. This is the first step in the technical phase.
- **Implementation**: Depending on the design document, actual code is written here.
- **Integration and Testing**: All pieces are brought together and tested. Bugs are removed in this phase.
- **Acceptance, Installation and Deployment**: This is the final stage where software is put into production and runs the actual business.
- **Maintenance**: This is the least glamorous phase, which runs forever. Code changes, corrections, additions, etc., are done in this phase.

Waterfall is suited for low risk in areas of user interface and performance requirements, but high risk in budget and schedule predictability and control. Waterfall assumes that all requirements can be specified in advance. But unfortunately, requirements grow and change through various stages, so it needs feedback from one stage to another.

### Spiral Model

The Spiral Model removes the drawbacks of the waterfall model by providing emphasis on going back and reiterating earlier stages a number of times as the project progresses. On a broader level, it is a series of short waterfall cycles, each producing an early prototype representing a part of the entire project. It also helps demonstrate a Proof of Concept at an early stage of the software life cycle.

### Build and Fix Model

This is the way freelancers work: write some code and keep modifying it until the customer is happy. This approach can be quite dangerous and risky.

### Rapid Prototyping Model

This model is also called Rapid Application Development. The initial emphasis is on creating a prototype that looks and acts like the desired product. A prototype can be created using tools different from those used for the final product. Once the prototype is approved, it is discarded, and real software
