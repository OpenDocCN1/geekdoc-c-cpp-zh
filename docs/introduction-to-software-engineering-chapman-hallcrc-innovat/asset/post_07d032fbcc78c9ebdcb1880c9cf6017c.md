
collective inquiry process ran counter to the traditional internal and external competition modes of the past.

Work was not conducted from a detailed set of requirements or design as was the tradition for older projects. Rather, each member was driven by some broad guidelines and perhaps some fuzzy requirements. In this way, everyone spent the majority of his or her time doing work on the product rather than creating detailed documents. Because the fuzzy requirements did not force the “Not Invented Here Syndrome,” more possibilities were opened to the team. The attitude projected was more of “I can’t tell you what I want, but I’ll know when you get there!”

This broad attitude encouraged creative grouping of functions in the different phases of a satellite mission and the application of nontraditional software to solve problems. For example, the team used LabView, a relatively inexpensive software package typically used to test engineering bench instruments controlling experiments, to service functions that would normally be performed by three distinct groups of people. Recall that we have used the common term COTS (commercial off-the-shelf) software for the use of such commercial products within applications.

I hope it is clear that this use of the relatively inexpensive LabView software within this application would have not been possible if the agile development team did not understand the software’s capabilities and how these capabilities could be applied to nontraditional applications in this project. Keep in mind that the team would have to know precisely what kinds of data interfaces the LabView software had in order to integrate its input and output with other large-scale software components. This illustrates the need for members of agile development teams to be well versed in the application domain. This knowledge of the data interfaces would be a critical step in the management of the project. Such a description would be in some form of an ICD (interface control document).

It is natural to ask what the requirements looked like at this point in the agile development process. After all, the systems developed are highly likely to have a long lifetime of producing useful scientific data.

The starting point was a general description of what the software was likely to do. Many of the details were deliberately left fuzzy at the beginning, awaiting clarification during the agile development process.

The clarification process is unnerving, especially to senior-level managers who may have limited familiarity with agile processes. The functional capabilities of the software components become part of the requirements of the desired system! Here is how this works, at least in the case study discussed here.

LabView, which was originally designed for testing engineering bench instruments that ran experiments, could receive and output data at certain rates, and these rates of data transmission would be used as part of the requirements. A major part of requirements that were created in the traditional method of requirements development would be needed to provide information on the status of the spacecraft’s health and safety, and these requirements could now be provided much more quickly.

Once the system is built, the requirements would be placed into an archive where they would be made available to others if and when future changes would be needed. (Recall

![](img/6aa418b527f154149be108dbc7a8d173_166_0.png)

FIGURE 3.13 Decreasing time to gather requirements as a function of the team's increased experience in the use of agile methods.

that such changes are considered to be part of software maintenance, which is the primary topic discussed in Chapter 8). It is highly unlikely that the same agile development team used to create the software would be used if these maintenance changes were necessary, so documentation of requirements (and design and so forth) is absolutely necessary.

Figure 3.13 shows the pattern of improvement of the requirements-gathering process for a series of software projects using agile methods. The later projects, largely developed after the team became more adept at employing agile development processes, are shown at the right-hand side of the graph.

You might have noticed that there is a potential divergence of interests that might occur in this case study. The LabView software is sold in many places and the relatively small number of seat licenses purchased by NASA is not likely to affect decisions by LabView’s manufacturer to change the project greatly or even discontinue it. What happens to systems that use this software as a COTS product within a larger system? (We will discuss this issue in Chapter 8 in more detail when we describe the evolution of systems.)

An important recent paper by Jacobson et al. (2014) suggests that an approach named SEMAT (Software Engineering Methodology and Theory) can improve the requirements process by, among other things, detecting systemic problems and taking appropriate action. Checklist information can be found at http://www.ivarjacobson.com/resource.aspx?id=1225. Be sure to read the blogs, especially the one created on March 24, 2014.

## 3.16 THE MAJOR PROJECT: PROBLEM STATEMENT

So far, we have discussed the requirements process at a relatively abstract level. It is now time to illustrate the process by considering a concrete example of moderate size. As was indicated in both the Preface and Chapter 1, this example will be discussed throughout the remaining chapters of this book. The only thing unrealistic about the running example is that it is necessarily small enough in order to be discussed completely within the context of this book.

We now describe the setting of the problem to be solved. A major difficulty faced by software managers is the lack of good tools for measurement of software and for determining if an implementation of source code for a project is consistent with the original software design.

Imagine two software professionals meeting over an informal meal at a local restaurant. The two of them are old friends, with one of them being a high-level employee whose many responsibilities include managing the other. We will call the Manager and the Software Engineer, respectively. The Software Engineer is also a manager, but only manages a small team. Being ambitious, the Software Engineer wishes to change this. Career advancement is a major goal of the Software Engineer.

The Manager is complaining about the difficulty in obtaining good information about the size of the projects that are under her direct or indirect control. The Manager also complains about having to monitor the organization’s software development in three different languages: C, C++, and Java. The Manager also complains about the lack of software tools that enable maintainers of code to examine the program’s control flow structure. In addition, she does not have any good way of tracking the software problems reported against systems at a lower level to the particular functions or source code files involved. There is a lot of data that has been collected about software errors, but the Manager just cannot use it efficiently.

The Software Engineer hears the problems of an old friend and would like to help. In addition, quickly providing a set of high-quality software tools can provide enormous visibility, aiding in career enhancement. The Software Engineer makes a mental note to consider this problem more fully. The conversation then turns to office gossip and politics.

While driving back to the office, the Software Engineer decides to work with a colleague to develop a set of requirements for what the Manager needs. The two of them will work together as a requirements team. They will produce a proposal to develop the software to meet the Manager’s needs. If the proposal is accepted, resources will be allocated.

This scenario is not as far-fetched as it might appear. Many of the best software products had their inception at informal meetings such as the one described in this section. (Several agile software development projects get started this way.) Many other excellent ideas never became products because there was no follow-through. The Software Engineer is aware of this and is also aware of the many current demands on the time of the Manager, who will have the final say about the approval of the proposed project. The Software Engineer thus resolves to do the best job possible in developing the requirements, while making as few demands as possible on the time of the Manager.

## 3.17 THE MAJOR PROJECT: REQUIREMENTS ELICITATION

The next step in our discussion of requirements development for this example will take the form of an imaginary dialogue between the customer and the requirements team. The purpose of the dialogue is to illustrate the way that experienced requirements teams discern any omissions or hidden biases from the customer so that they can be used in the requirements as appropriate. Since not all of the dialogue will take place in the presence of the customer, we will use interludes to indicate the internal discussions that should be hidden
