
In 1980, John Zachman published his “Framework for Information Systems Architecture”, wherein he tried to establish a comprehensive set of categories for understanding the body of knowledge that is information’s role in an enterprise. His great insight was to recognize that, in the development of information systems, different participants have very different views of the effort. In particular, he identified six different perspectives or views. In 2003, your author modified the terms for the central three of those. He did not, however, change the fact that, fundamentally, there are two overall categories: views of the business, and views of the technology. Specifically, the perspectives are:

## Views of the Business

- 1. Scope (planner’s view): This defines the enterprise’s direction and business purpose. This is necessary in order to establish the context for any system-development effort. It includes definitions of the boundaries of system-development or other development projects.

- 2. Enterprise model (owner’s view): This defines—in business terms—the nature of the business, including its structure, processes, organization, and so forth.

- 3. Model of fundamental concepts (essential view): This row (called the “information-system designer’s view” in Mr. Zachman’s original version), defines the business described in Row Two, but in more rigorous terms. Note that to arrive at this view, it is necessary to examine the underlying essence (fundamental structures) of the business owners’ views of the enterprise.

## Views of Technology

- 4. Technology model (designer’s view): This row (called the “builders’ view” in Mr. Zachman’s version) is the first perspective that deals with technology. It describes how technology may be used to address the information-processing needs identified in the previous rows. Here, object-oriented databases are chosen over relational ones (or vice versa), kinds of languages are selected, an approach to structuring programs is selected, user interface techniques are identified, and so forth.

14 John Zachman, 1987, “A framework for information systems architecture”, IBM Systems Journal, Vol. 26, No. 3. (IBM Publication G321-5298)

15 David Hay, 2003. Requirements Analysis: From Business Views to Architecture. Englewood Cliffs, NJ: Prentice Hall PTR.

- 5. **Detailed representations (builder's view):** This row (called the “sub-contractor’s view” in Mr. Zachman’s version) sees the details of a particular language, database storage specifications, networks, and so forth, from the view of the person actually building new systems.

- 6. **Functioning system:** Finally, a new view is presented to the organization in the form of a new system.

The original version of the Framework then addressed, for each of these “rows”, the dimensions of what each row views: data (what), activities and functions (how), and locations (where).

For purposes of this discussion, we are concerned only with the first column: data (and, to a lesser degree activities) and the middle three viewers: business owner, architect, and designer. The groups we are discussing in this book are shown in the graphic representation of the Architecture Framework shown in Figure 1-1.

![](img/c31c90e53745e5fc12ae82be28946df4_29_0.png)

A particularly powerful tool for describing the nature and structure of a business is the entity/relationship diagram. Among other things, the technique can be used to produce a “conceptual data model”. Unfortunately, in our industry, there are several definitions for “conceptual data model”, as will be discussed in more detail in Chapter Two. For our purposes, there are two kinds that are of interest: the *semantic data model* and the *architectural data model*. Either is a drawing of things or objects of significance to a business, along with relationships among them. Also, in either case, the model can be used to allow business people to see clearly what things about the business the analyst may have misunderstood. Finding such misunderstandings during a modeling session (and correcting them, of course) is vastly cheaper than finding them embodied in a system that was subsequently built at great expense. This, among other things, provides a very good basis for the data management objective of managing a company’s data as a corporate resource.

## Business Owner's View

The business owner’s view (the “Row Two” model) can be supported, to some degree, by a semantic data model, where entity classes represent only the concrete things seen by business people in their terms. It is not, however, very effective at representing the different terms people use for the same things, or for representing different things that may have the same name. Because of the often conflicting ways different people describe their worlds, therefore, it is often better to use something like the semantic language, *Web Ontology Language (OWL)*, or the English (or other natural) language descriptions that constitute the Object Management Group’s approach to semantics and business rules, *The Semantics of Business Vocabulary and Business Rules*.

The Web Ontology Language (OWL) is actually one of a succession of languages developed for the *Semantic Web*—an extension of the World Wide Web that addresses the structure of data, not just web sites. The idea is that sentences can be expressed in a structured way, where each of the terms is reference to an identified object on the world-wide web. The structure of the sentences is defined in terms of the *Resource Description Framework*, an approach that reduces all language to subjects, predicates, and objects, predicates, and objects. Thus, the sentence that “a **Pension Plan** (is) Based On a **Component of Legislation**” is an RDF expression (with the terms “Pension Plan” “Based On” and “Component of Legislation” all identified as terms on the world-wide web. Ideally, by using the same **Unique Reference Identifier (URI)** all occurrences of a term would refer to the same definition, although people are not required to use the same URI for a term, so this is not guaranteed. The **Web Ontology Language** (OWL) takes this further to provide semantics for making inferences from the basic sentences.

- • For the best introduction to the Semantic Web and the OWL, see Dan Alleman and Jim Hendler. 2009. *Semantic Web for the Working Ontologist: Effective Modeling in RDFS and OWL*. (Boston: Morgan Kaufmann).

This is a relatively new way of setting out to define a business, which specifically makes it possible to capture exactly the language used by any business person, and provides a way to make the definitions consistent.

The Object Management Group (OMG) published a different approach to business semantics in 2008, *The Semantics of Business Vocabulary and Business Rules* (SBVR). This also attempts to provide structure to language for expressing rules. Here, without using the World Wide Web, each term is also carefully defined, as well as the propositions that link them together. For example, in the context of a rental car agency, a **Branch** is defined as a **Rental Organization unit** that has *rental responsibility*. This is the definition of “Branch”, in terms of “Rental Organization”, a term that is defined elsewhere, and *rental responsibility*, a predicate that is defined elsewhere.

## Architect's View

A more powerful way to use the entity/relationship approach is to describe the architect’s view (“Row Three”). This **Essential Data Model** is specifically concerned with identifying the language that describes what

- To learn about SBVR there are two sources: 1) The source document is “Semantics of Business Vocabulary and Business Rules”. 2008. Object Management Group. http://www.omg.org/spec/SBVR/1.0/pdf. The descriptions here are dense, but it is thorough and logically approached. And there is a Case Study. 2) A more accessible approach is to preview Graham Witt’s forthcoming book on the subject in a series of articles at http://www.brcommunity.com/b461.php.
