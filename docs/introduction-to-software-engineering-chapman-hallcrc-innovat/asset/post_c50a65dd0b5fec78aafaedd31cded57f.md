
Sufficient time should be allotted for questions during each major section of the requirements review. The goal is to have a clear, comprehensive document.

The next type of requirements review to consider may be characterized as an inspection. The typical set of (oversimplified) inspection guidelines is described next.

The system requirements must answer the following:

- Which hardware platform will be used and which operating system versions will be supported?
- Will the different versions of software run on different computers and operating systems? If so, which ones?
- Will the file formats be consistent across operating systems?
- Will the software have a graphical user interface?
- Will the software's graphical user interface be consistent with that of the operating system and with other applications running in the same environment?
- Will there be multiple implementations, such as a minimal size for laptops with small amounts of memory and disk space, and larger implementations with more support files and features, to be used in computers with fewer limitations on memory and size?
- What are the minimal system requirements, in terms of memory size and available hard disk space?
- Will the program's existence in memory cause problems for other applications that are also running on the computer?
- Are there any other software packages, such as word processors, spreadsheet programs, database managers, or drawing tools, with which the program must be able to share data?
- Will online help be provided within the software?
- How will the software be delivered?
- Will the software be provided in compressed or uncompressed form?
- Will installation and setup software be provided?
- Will training be required?
- Are there any real-time constraints, such as completion of certain operations within specified limits?

The requirements-gathering process has two complementary principles (Berry, 1995):

- 1. The requirements for the system must be modified and refined until the system can be developed by software designers and coders who are familiar with the fundamental algorithms of the application domain but who are ignorant about the requirements engineering process. The eventual requirements will be so complete and unambiguous that the design will be clear and the coding can be done easily by implementing standard, well-known algorithms.
- 2. The requirements for the system must be modified and refined until the system requirements can be understood by requirements engineers who are knowledgeable about requirements engineering but who know nothing about the application domain. The eventual requirements will be so complete and unambiguous that the requirements engineer will understand them completely, even without knowledge of the application domain.

The requirements for the system must be iterated until each of these two principles is true for each of the requirements.

The following tasks must be completed in order to develop specific verifiable requirements:

- 1. Number each of the requirements.
- 2. For each requirement, develop a specific, unambiguous test case that will determine if the requirement is met.
- 3. If you are unable to develop a specific, unambiguous test case that will determine if the requirement is met, either rewrite the requirement or break it down into smaller requirements until you can develop a specific, unambiguous test case that will determine if the new requirement is met. If new requirements are created as a result of breaking down existing requirements, number them using dotted notations showing the origin of the requirements. (Thus, new requirements obtained by breaking down requirement 3 will be numbered 3.1, 3.2, and so on.)
- 4. Repeat the process in steps 1 through 3 until you can develop a specific, unambiguous test case that will determine if the requirement is met.

Once you have developed a specific, unambiguous test case that will determine if each system requirement is met, it is time to determine the feasibility of implementing the requirements.

For each requirement developed for the system, perform the following tasks:

- 1. Develop a high-level design that will be used to implement the specific requirement.
- 2. Iterate that design until the design is sufficiently detailed to bring to a programmer.
- 3. If any requirement cannot be designed so that it can be implemented as code, mark the requirement as ambiguous or unimplementable and then review the requirements. (Some of the requirements, although individually testable, may be inconsistent with other requirements.)
- 4. If any of the requirements are inconsistent, revise the set of requirements to remove the inconsistency.

Once requirements have been developed, the customer must be given an opportunity to interact with them. Determine if you will present the system to the customer as a series of prototypes or as a single delivered system.

If the customer will be given a series of prototypes, begin development of the initial prototype. In this case, the customer is allowed to interact with the development process and to make changes up to the last possible minute. If the customer will only be given a single-system delivery, iterate with the customer to determine if the project team is building the right system.

You can see from the aforementioned guidelines that requirements reviews are serious affairs and demand considerable resources from an organization. Experience indicates that they are worth it.

It is clear that development of requirements is a major part of software engineering. An assessment by the quality assurance (QA) team is definitely appropriate for any requirements document produced. The QA assessment can take place before, during, or after a requirements review, depending on the organizational structure.

As promised earlier in this section, we now discuss some issues in requirements reviews as they can be used for an agile software development process. A quick examination of the online literature on requirements reviews for agile processes suggests that, especially in the relatively early years of the adoption of agile processes, say, before 2008, there was considerable difficulty in getting design reviews to work well in agile environments. The consensus appears that the difficulty was the tendency to try to force all features of, say, reviews in the classical waterfall software life cycle into an agile review (Goth, 2012).

The common thread from successful agile projects is that reviews should be limited in frequency and duration, and should include designers and customer representatives who are highly knowledgeable experts in the particular application domain. The requirements review has to result in testable requirements, because the agile team will be under severe pressure to complete their projects within strict deadlines. You will see that these issues were an integral part of the self-organizing teams discussed in the case study in Section 3.15.

## 3.14 A MANAGEMENT VIEWPOINT

In many very large software projects, the overall project manager may have a separate manager for the requirements, design, coding, and testing teams. It is perhaps more common for the project manager to provide guidance to each of these teams, while remaining in overall control. For simplicity, we will have to ignore the extra level of management and assume that one manager is responsible for the entire project. In this section we will describe what this manager expects from the requirements phase. We describe both the product that he or she expects to be delivered and the process by which it is created.

The goal of the requirements process is to obtain a clear, unambiguous, consistent, and complete set of requirements. The manager wants these in a timely manner because he or she has deadlines that are usually imposed by higher authorities within the organization. He or she will expect frequent updates as to the requirements-gathering process. These updates may be informal. More likely, there will be weekly or monthly written status reports, perhaps with requirements reviews.
