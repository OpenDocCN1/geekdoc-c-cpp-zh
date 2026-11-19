
concentrator CPU
remove data from concentrator queue
}
When time for output from CPU
{
receive output data from CPU
place on medical device terminal concentrator's output queue
include information to identify terminal
send output data to terminal queue
remove data from medical device terminal concentrator queue
}
}
}

![](img/6aa418b527f154149be108dbc7a8d173_199_0.png)

FIGURE 4.5 A portion of a flowchart for a medical device terminal concentrator. (From Leach, R. J., Object-Oriented Design and Programming in C++, Academic Press Professional, Boston, 1995. With permission.)

Of course, many different representations can be used to describe the same system; we are not restricted to flowcharts. The next design representation we discuss for this small example is the data flow diagram.

An example of the data flow description of a program in one graphical notation is given in Figure 4.6. The data flow diagram shown in this figure describes one direction of flow for the terminal concentrator example previously described. The medical device terminal concentrator system can be described completely by a more elaborate diagram. You will be asked to do this in the exercises.

In reality, changes in technology and rapid turnover in the software engineering industry mean that a software designer must be familiar with several different design representations.

The entity-relationship, or E-R, model is common in database design. Another is the information model that is frequently used in artificial intelligence and expert systems. We will discuss each of these models briefly in this section.

An E-R diagram represents a set of fundamental quantities, known as entities, and the relationships between them. The labeling of the arcs in the E-R diagram indicates the nature of the relationships between the different entities connected by each arc.

An E-R diagram can serve as a starting point for a preliminary set of objects. The diagrams' relationships often suggest some possible methods, or transformations, on objects in the system.

This method is only a first step in the development of a complete description of the objects and methods in a system because the E-R diagram generally lacks any self-transformations of an object. Thus, constructors, destructors, and initializers are not generally evident from E-R diagrams. Tests for equality are typically not clear. Many other common methods are not easily represented in E-R diagrams.

![](img/6aa418b527f154149be108dbc7a8d173_200_0.png)

FIGURE 4.6. A data flow representation for a medical device terminal concentrator.

TABLE 4.1 A Methodology for Determination of Objects

1. Choose a candidate to be an object.
2. Determine a set of attributes and their possible sets of values. Use the has-a relation. List all relevant transformations on the object.
3. Develop an initial set of transformations on the object to serve as member functions. The list of attributes and their values provide an initial set of transformations by determining the value of, and assigning a value to, each attribute of an object. Constructor, destructor, and I/O functions should also be included.
4. Determine if there is more than one example of the object. If so, then place the proposed object in a set of potential objects. If not, discard it because it fails the multiple examples test.
5. Apply the is-a relation by considering all sentences of the form "object 1 is a object 2". Objects considered for this relation should include the object under development and any other objects believed to be related. (The class library and any SDK should be considered during this step of the process.) Each valid sentence should lead to an inheritance relationship. Each inheritance relationship should be illustrated graphically.
6. Use polymorphism and overloading of operators (and functions) to check if we have described the objects in sufficient detail. Check the object description if no polymorphism or overloading is found.
7. Use the uses-a relation "object 1 uses object 2" to determine all instances of client-server or agent-based relationships. Use these relationships to determine issues of program design.
8. Review the object, its attributes, member functions, inheritance properties, polymorphism, overloading, and relationships to other objects to determine if the object is complete in the sense that no other functions, attributes, or relationships are necessary.
9. Repeat steps 2 through 8 for all combinations of relevant objects (triples, quadruples, and so on) until the object's role in any proposed system has been adequately described.

The observations of the utility of E-R diagrams in treating objects can be summarized as follows:

- If an E-R diagram already exists, use the entities as initial choices of objects and methods. Pay particular attention to the need for self-transforming methods such as constructors, destructors, and initializers.
- If no E-R diagram exists, do not bother writing one. Instead, proceed to the description of objects using the process in Table 4.1.

## 4.5 SOFTWARE ARCHITECTURES

The term software architecture has been used in many different, often conflicting, ways in the software engineering community. Regardless of the specific context, the term is commonly used to describe the organization of software systems.

We define it as follows: An architecture is the definition of the key elements that constitute a system, their relationships, and any constraints. We will view architectures as being composed of several types, each of which is also an architecture. We use the approach of Ezran, Morisio, and Tully in our description and classification of architecture types (Ezran et al., 1999).

Generally speaking, architectures of software-based systems can be classified into several categories:

- A business architecture describes the structure of the business tasks performed by the organization and the mechanisms by which the system supports these business tasks. The description of the business architecture is often created by a business analyst who is an expert in this particular business.

- A physical architecture describes the structure of the hardware platform(s) or network(s) on which the system will operate. Often, much of the physical architecture of a system is greatly simplified by the use of cloud.

- A logical architecture describes the structure of the business and application objects. This architecture is often part of an object-oriented view of a system. Accordingly, the description of the logical architecture is often created by an object analyst who is well versed in object technology.

- A functional architecture describes the structure of the potential use cases and the requirements from a user's point of view. Again, this architecture is often part of an object-oriented view of a system.

- A software architecture describes the structure of the system into layers, such as the OSI (Open Systems Interconnection) seven-layer model of data communications or the layered architecture of the UNIX operating system. (See Figure 4.7 for a view of the layered architecture of UNIX.) A decision to decompose a system into a client and a server would be part of a software architecture.

- A technical architecture describes the structure of the major interfaces in the software architecture. Elements of a technical architecture include the application programming interfaces (APIs), middleware, database management systems, graphical user interfaces, and other glueware or bridgeware needed to interface components at various layers in the software architecture. Decisions to use CORBA, DCOM, Java RMI, or RPC or even cloud computing, with a protocol such as HTTP, SOAP, REST, or JSON, would be reflected in this type of system architecture. (The HTTP, SOAP, REST, and JSON protocols will be discussed in Section 4.6.)

- A system architecture describes the structure of the business, application, and technical objects and their relationships. The description of the system architecture is often created by a systems analyst.

- A deployment architecture describes the structure of the mapping of the system and technical architectures onto the physical architecture. The deployment architecture includes a static view of the basic files that will be necessary and a dynamic view of the concurrent processes and threads, and the mechanisms for their synchronization and communication. Decisions to place a thread on a particular computer or to have an autonomous agent performing computation on a processor that is idle would be reflected in this type of architecture, as would a decision to use some sort of cloud service.
