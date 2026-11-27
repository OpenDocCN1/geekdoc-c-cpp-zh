# An approach for analysis and flexibility of business rules in legacy systems

Alessandro Viola Pizzoleto¹, and Antonio Francisco do Prado¹

¹Departamento de Computação, UFSCAR, São Carlos, São Paulo, Brazil

Abstract—The constant inherent variations in the organizational world, in various domains, require increasingly frequent and varied changes in the rules of business organizations. Consequently, these must be sufficiently flexible so that they can easily adapt to scope change from which they were designed. This paper presents a service-oriented approach to flexible business rules based on refactoring of source code. Case studies in the field of Education were developed to validate the proposed approach.

Keywords: SOA; Business Rules; Flexibility; Software Re-engineering; Reverse Engineering.

# 1. Introduction

The inherent challenge in the organizational world increasingly requires agility and innovation so that technological solutions, software, quickly suite the needs imposed by the market and the evolution of its processes. To achieve the goals, this, in turn, should be easy to understand and maintain, especially in its business rules, as they represent the activities of the organization. The software used by organizations today requires great efforts of its responsible to continue operable due to the complexity with which they were designed and developed.

Where legacy software is mentioned, there is the notion that the latter was developed using resources and methods currently outdated, and very often with missing or outdated documentation. Maintaining this type of software can be traumatic, requiring large human effort, and significantly increased the risks to the business, since the source code is complex, not standardized and without comment. Thus, an approach that identifies, classifies, characterizes and refactors business rules contained in it is necessary in order to flexibilize them, hence improving its understanding and reducing the risks in each maintenance, being it evolutionary or corrective.

The flexibility of business rules is not a recent study and has been studied by many researchers in the last decade. A point to note is the main focus of the research conducted and identified to be directly related to business process and not specifically the business rules that are part of the process representing and describing its activities. Some of the solutions are aimed at setting techniques used in the definition of business processes allowing them to be already modeled and implemented with a high level of flexibility

[1]. Others are centered in mechanism whose purpose is to measure the degree of flexibility of business processes [2] [3] [4], and there are researches that presuppose the need to define specific languages to make flexible business processes, based on the rules as foundations for the processes to achieve the purpose for which they were created [5] [6].

The reminder of the paper is organized as follows: Section 2 presents the main concepts and technologies used in the proposed approach; Section 3 describes the proposed approach to support the flexibility of business rules in legacy systems; Section 4 evaluates the approach through a case study; Section 5 discusses the related work; and finally, Section 6 concludes.

# 2. Background

The following subsections introduces the two main concepts to have a better understanding about the proposal: the Business Rules, Business Process Management, Flexibility and Service Oriented Architecture.

# 2.1 Business Rules

Business rules are abstractions of organizational policy and best practices in an organization, in order to assert their business structure or to control and influence their behavior, as well as to describe operations, definitions and constraints imposed on the organizational business process. In Business Process Management (BPM), these represent the business process activities [7].

When formally specified, the business rules are used in the execution of processes, representing its activities. In software engineering, it is used to support the development of systems that use them and respect their standards [8].

The development based on business rules systems presents some characteristics that facilitate its implementation and maintenance, among them stand out [8]:

+   • are externalized and shared by multiple systems;
+   • changes are implemented quickly and at low risk;
+   • reducing costs arising from changes in logic processes;
+   • reduction of development time and implementation processes.

Such characteristics significantly increase the flexibility and maintenance of its business rules. Business rules can be represented with a construction IF (condition) THEN, comparing variables with a certain value and then performs