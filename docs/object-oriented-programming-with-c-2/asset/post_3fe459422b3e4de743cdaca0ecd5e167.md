
## Chapter 1

Object-Oriented Programming (OOP)

An Overview

### 1.1 Introduction

The process of software development involves the application of various tools and techniques for the design and development of software systems. During the last few decades, many new tools and techniques have been invented for the development of efficient software systems. The main motivation for the continuous development of these tools and techniques has been to help the software developers handle the increasing complexity of the software systems and develop the efficient ones. The major reason for the failure of software projects is due to the inability of the software developers in handling the complexity efficiently. Inability to handle the complexity of the problem results in failure of the software in meeting the desired requirements and results in higher cost. One of the major goals of the software development team is to hide this complexity from the user and to create an illusion of simplicity. Complex systems are hierarchical with multiple levels and each level represents different levels of abstraction with clear boundaries between the levels. The increasing complexity of software system is due to the increase in the user requirement. The complexity in a software system is arbitrary in nature which varies from application to application. However, every complex software system shares the following common characteristics:

- 1. Hierarchical structure: Most of the complex systems are organized in the form of a hierarchy where they are decomposed into a number of interrelated subsystems. Each of these subsystems, in turn, is decomposed into a number of subsystems iteratively until simple elementary components are reached. These subsystems are the part of the larger complex systems which interact with each other to achieve the goal of the system for which it is designed.
- 2. Relative primitiveness: A complex system is hierarchic with multiple levels. The level up to which a complex system is decomposed into elementary components depends on the observer. The primitiveness for one observer at a particular level of abstraction may be different for another.
- 3. A complex system: It is decomposed into a number of interrelated subsystems which interact with each other. These components may be either independent or can have weak dependency.

In addition, these subsystems contain many components with strong intracomponent linkage. Hence, every complex system has strong intracomponent linkage which is much higher than intercomponent linkage.

- 4. The development of complex systems: The development of complex systems is the gradual evolution from simple systems with improvements to existing systems over a period of time. The components which were considered as complex may become primitive while designing more complex systems.
- 5. Hierarchical systems: They are the composition of different subsystems in various combinations and arrangements.

### 1.1.1 Complexity Handling Approaches

The fundamental goal of the software developer is to hide the complexity from the user level. Different approaches have been adopted by the developer for this purpose. The two fundamental approaches to handle the complexity are:

- 1. Decomposition
- 2. Abstraction

### Decomposition

The fundamental approach to reduce the complexity is to decompose the complex system into a number of smaller and simpler meaningful subsystems. The two different ways to decompose the system are:

- (i) Algorithmic decomposition: In this approach, the complex system is decomposed into a number of modules which can be refined independently. Each of these modules denotes a major step in the overall process. Some of the popular programming techniques such as modular programming, top-down, bottom-up and structured programming are all based on this approach.
- (ii) Object-oriented decomposition: In this approach, the complex system is decomposed into a number of objects according to the key abstractions in the problem domain. The objects show some well-defined behaviour. In the algorithmic decomposition approach, the problem is simply divided into some meaningful steps, but in the object-oriented approach, the decomposition is based on the principle that each program object corresponds to some real-world object.

Many design methods have been proposed to address the increasing complexity of the software system. The three main categories of design methods are:

- 1. Top-down structured design
- 2. Data-driven design
- 3. Object-oriented design

In the first approach, the system is designed as a collection of hierarchical subsystems, with each subsystem doing a part of the main work. The major limitation of this method is that it does not address the issues of data abstraction and information hiding. It does not scale well for extremely complex systems. Compared to the top-down approach, in the data-driven design approach, the structure of the system is based on the relationship between the input and output and can be applied to many complex systems. In the object-oriented design approach, the program is designed as collection of co-operating objects which are the members of a particular class.

### Abstraction

It is another technique to handle the complexity wherein essential details are ignored while concentrating only the essential detail. By hiding unnecessary details and revealing only what is necessary, complexity can be greatly reduced. It is a way of representing the essential features without revealing the background details.

The major difference among various programming languages is the way the complexity is handled and the type of abstraction they provide. In an object-oriented model, the complexity issue is addressed through the principles such as abstraction, encapsulation, modularity, hierarchy, typing, concurrency and persistence. The main motivation for the evolution of object-oriented programming is to eliminate the flaws in the earlier high-level languages. It is a new approach to organize and develop programs that eliminate some of the major drawbacks of earlier generation languages.

### 1.2 Generations of Programming Languages

Some of the earlier high-level languages and their major weakness are discussed here.

### 1.2.1 First Generation Languages

These languages were mainly used for scientific and engineering applications. They provide features for scientific calculations and their application domain was restricted only for mathematical computations. These languages were superior to machine language and assembly language which are completely machine-dependent. In these languages, program is nothing but set of steps with each step doing some meaning operations. Some of the languages of this generation are FORTRAN I, ALGOL, IPL V, etc. These languages were suited for small problems, but as the size of the problem increased, they fail to produce the desired result. Compared to machine and assembly languages, they are more oriented towards problem rather than the machine.

### 1.2.2 Second Generation Languages

One of the major weaknesses of the first generation languages was their limited capability and limited application areas. By this time, capability of the computer was increased and the machines were much more powerful than their earlier counterparts and, hence, the problem domain was widened and the computers were used for business applications as well. The languages developed during this period emphasized more on function abstraction and, hence, were more suitable for solving bigger problems. Here the primary focus was on telling the machine what to do, such as read from the file, sort the content and copy the output to a file, etc.

The general structure of first and early second generation languages is shown in Fig. 1.1, where the building blocks are subprograms and the data was global in nature. The data can be accessed by any subprogram. Due to the dependency of the subprograms on global data, an error in one part of the program has consequential effect on other part which makes program modification difficult. In addition, the integrity of the original design is lost whenever modification was made to the subprograms. Another

![](img/bc211b2924a9211e08d4110028fe6150_22_0.png)

Fig. 1.1 General structure of first and early second generation languages.
