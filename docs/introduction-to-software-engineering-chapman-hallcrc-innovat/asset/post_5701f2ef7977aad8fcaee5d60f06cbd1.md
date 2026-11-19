
limited in time. The number of personnel will decrease as the testing and integration phase comes to an end. The last number represents the people needed for maintenance of the software. If the system has a long operational life, then it is easy to see that the cost of the maintenance phase will be the largest cost in the system, as we stated before.

Several techniques are often used for project scheduling. Two of the most common are:

- Milestone charts
- Critical path methods

A simple example of a milestone chart was previously shown in Figure 1.4. (Other examples of milestone charts were given in Figure 1.6 and Figure 1.8 for the rapid prototyping and spiral models, respectively. See Chapter 1.) A slightly more elaborate one with milestones for two different releases of the same system displayed is illustrated in Figure 2.5. Note the multiple releases of the software. In organizations, such charts will include both the projected and actual dates of the individual milestones. Note also that reviews must be held for each milestone that is a deliverable product.

A less common method of planning and representing schedules is to use so-called “critical path methods.” Critical path methods are based on the assessment that certain events are critical in the sense that they fundamentally affect several other decisions. Once these critical decisions have been determined, any events not affected by the critical ones can be scheduled at any time. For example, an ICD that describes precisely the interfaces between component subsystems must be produced and reviewed before a major effort in subsystem design and implementation begins. (We will describe ICDs in Chapter 4 when we study detailed design.)

![](img/6aa418b527f154149be108dbc7a8d173_103_0.png)

FIGURE 2.5 A typical milestone chart for a software project with multiple releases, following the classical waterfall software development process.

You should note how object-oriented design is consistent with the determination of critical paths in software development. If we can describe the methods of an object in terms of an abstract class, then we know the class interface, and hence anyone developing a class that will interact with this class has enough information to develop code. That is, if we develop a class with complete descriptions of the number and type of arguments to methods of the class, as well as the type of return values of methods in the class, then the design of the implementation of the abstract class's methods can proceed concurrently with the implementation of the details of the methods of the class during coding.

Clearly the determination of the abstract interface of a class that is to be used by another class is on the critical path, while coding the details of a member function that uses this interface.

A similar situation occurs at many places in every software development life cycle. You will be asked to study this point in the exercises.

## 2.6 PROJECT MEASUREMENT

Systematic project management usually requires measurements of the software development process. Recall that the Capability Maturity Model (CMM) of the Software Engineering Institute specifies that the software development process must be measurable. The higher levels (levels 4 and 5) of the CMM specify that “the software development organization has quantitative feedback systems in place to identify process weakness and strengthen them proactively” (level 5) and “detailed software process and product quality metrics are used to establish the quantitative evaluation foundation. Meaningful variations in process performance can be distinguished from random noise, and trends in process and product qualities can be predicted” (level 4). You might compare this to what is stated in the CMMI model.

How can a process, as opposed to a tangible product, be measured? As before, using the GQM paradigm of Basili and Rombach is helpful. Some obvious goals are to produce the software to meet the system requirements, on schedule, and within budget.

Related questions for these goals include:

- Have milestones been met?
- Which items are behind schedule?
- When is the project likely to be complete?

A related question is the horrifying one:

- Is the project likely to fail?

Of course, many of these questions require detailed measurements before they can be answered.

It is easy to tell at a glance if a project is behind schedule. Unfortunately, this simple piece of information can tell us little without additional information. The additional information might include a graph of how the actual and predicted amounts of time spent on various life cycle phases compares to previous data in the organization’s baseline. It may be that the project is actually on schedule for completion, with the only difficulty being the relative amounts of time assigned for the completion of each activity. Alternatively, the project may be in serious trouble. The only way to tell is to develop the proper measurements.

What are the proper measurements? There is no absolute answer, given the wide range of software development environments. However, a manager is expected to have measurements of where the project is according to the schedule, and what costs have been expended so far.

## 2.7 PROJECT MANAGEMENT TOOLS

Project management is clearly an essential part of software engineering. As such, it can benefit from the application of high-quality software tools that automate some of the steps needed to coordinate projects. This will be our first discussion of an application of CASE tools. Later in this section we will discuss some less elaborate tools that are widely available and relatively inexpensive or even free.

Modern CASE tools for project management should help with the following tasks:

- Create and modify the project schedule
- Allow the schedule to be posted so that different project administrative personnel can view it and even make changes as necessary
- Support efficient resource allocation
- Identify critical items on the schedule and those items that depend on the critical ones
- Allow documents to be viewed by all authorized personnel
- Support different approaches to project management, so that the tool can be tailored to meet the organization’s way of doing business, rather than the other way around

Some typical commercial CASE software packages include tools for project management. Perhaps the most common stand-alone tools used for project management and planning are Microsoft Project and SPR KnowledgePLAN from Software Productivity Research. GanttProject is another project management software package that is free in some versions that may be adequate for small student projects. Information on these products can be found at the websites:

- http://www.microsoft.com/project/
- http://www.spr.com/home
- http://www.ganttproject.biz

The tools are flexible and interface with several existing applications for data collection, reporting, and statistical analysis.

What should you expect from software that supports project management? The answer is as varied as there are software development practices. However, you should expect to have software support for cost modeling, project planning, project scheduling and reporting, resource allocation, configuration management, management of change, and anything else that is appropriate to the project. In any event, the software should be configurable to be able to work with the reporting and control processes that are commonly used in your organization.

Configuration management support will be available for text-based documents using something such as Google Docs but not necessarily for other types of documents. In such cases, it would be nice to have a configuration management tool that works with the different types of software artifacts associated with a project.

## 2.8 ROLE OF NETWORKS IN PROJECT MANAGEMENT

In addition to the project management tools discussed in the previous sections and CASE tools that will be briefly discussed in future chapters, there are software tools and technologies that help the software development process that are beginning to be put into common use. Since the rate of technology advancement and movement into the marketplace is so rapid, we will be content with a brief overview of some important examples.

The most prominent force in changing the requirements process is, of course, the Internet and its resulting standards, such as Hypertext Markup Language (HTML), various word processors, PostScript and Portable Document Format (PDF) files, jpeg (Joint Photographic Experts Group), and mpeg (Motion Picture Experts Group). Standard file formats, graphical browsers, and powerful search tools allow relatively easy access to information.

Think of the advantages of project coordination over the previous methods. Project documents filled multiple loose-leaf binders, which made some offices impossible to work in because of the sheer size and quantity of the paper documents. There were sets of documents for each release of a software system, often making it impossible to store all of them. If a key member of a team was moved elsewhere within the software development organization, many essential documents were lost. The situation was even worse if a key person left the organization.

One of the most explosive growth areas is in what are commonly called “intranets,” which are systems of computers that are networked together using Internet standards but are effectively cut off from the entire Internet. In this approach, the restricted portions of the Internet can communicate with one another using Internet standards but with relative confidence that their work stored on this intranet is secure from unwanted outside access to sensitive materials. Thus, organizations are able to conduct their business with little worry about the security of commercial application tools. However, ensuring complete isolation of company intranets from unprotected external networks is hard to enforce in reality.

One compromise I have run across is a two-level security process. A company allowed me access to a portal for initial access to specialized, confidential information, and then another process was required to obtain details of a specific set of projects using a secure depository called a workforce collaboration group. You may be familiar with a similar, but
