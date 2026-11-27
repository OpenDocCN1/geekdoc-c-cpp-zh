
## 6 References

- [1] Akira Aizawa, "Game Theory Training", Kanki Publication, Inc, 2003
- [2] Takahiro Watanabe, "Game Theory (Illustrated Trivia)", Nathumi Publication, Inc, 2004
- [3] Koji Fukada, "Why social game is addicting? Customer satisfaction Gamification is change", Softbank creative, Inc, 2011
- [4] Kouyou Mathuura, Eji Furuki, Kenji Saito, "Recipe of cocos2d-x development", Syowa System Publication, Inc, 2013
- [5] Kouki Miki, "Smartphone game development in the cocos2d-x", Gizyuthu Hyoron Publication, Inc, 2015
- [6] Kosho Mori, "Gently start school in the development of the iPhone app", MyNavi Publication, Inc, 2012
- [7] Scott Rogers, Yosuke Shiokawa, "Game design of "level-up"", O'Reilly Japan Publication, Inc, 2003
- [8] Kazuya WADA, Masanori TAKANO, Ichiro FUKUDA, "Analysis Of User Playing Continuance On Smartphone Game.", Entertainment Computing Symposium 2014 (EC2014), pp 304-306, 2014-9
- [9] Tomoe SEKINE, "How use the internet long time in 20s and 30s.", Broadcast research and survey 63(4), pp 32-43, 2015

## An Approach for Generating Class and Sequence Models

Márcio A. Miranda²,³, Marcos G. Ribeiro⁴, Renan D. Tavares³, Thiago H. B. Dias³, Humberto T. Marques-Neto³, Mark A. J. Song³

¹Department of Computer Science / Centro Universitário UNA / Belo Horizonte, MG, Brazil ²Department of Computer Science / Federal Institute of Minas Gerais / Ouro Branco, MG, Brazil ³Department of Computer Science / Pontifical Catholic University of Minas Gerais / Belo Horizonte, MG, Brazil ⁴Department of Computer Engineering / Federal Center of Technological Education of Minas Gerais / Timóteo, MG, Brazil

marcio.assis@ifmg.edu.br, marcos.ribeiro@cefetmg.br, [rdtavares, thdias]@sga.pucminas.br, [humberto, song]@pucminas.br, mark@prof.una.br

Abstract—The use of domain-specific languages has been gaining traction in the requirement analysis and discovery process due to features such as establishing standardized team communication, allowing the automation of certain stages of the process, and bringing productivity gains without compromising quality. In this paper we proposed and implemented the Language of Use Cases to Sequence Diagram (LUCSED), a domain-specific language for the textual specification of use cases and, through our LUCSED-tool, automatically generate use case, sequence and class diagrams. To assess the viability of our solution, we carried out several tests aiming to cover a diversity of scenarios found in software development. Our approach can be useful in requirement analysis and modeling, and seeks to minimize problems present in natural language specifications such as: uncertainty, ambiguity, complexity and an intense dependence on domain knowledge by specialists.

Keywords: Automatic Generation, Class Diagram, Domain-Specific Language, Sequence Diagram, Use Case Specification.

## 1. Introduction

Currently, there are many different ways to analyze and specify software requirements, such as user stories, models and formal languages. To [1], capturing and mapping requirements is mostly done through textual use case specifications, so that even laymen are able to understand them. However, the inherent use of natural language can negatively affect artifact quality, due to difficulties such as ambiguity, redundancy, inconsistency and incompleteness [2], [3].

According to [4], representing requirements in a standardized way which is easily understood by all participants of a project can mitigate the problem, and even bring a certain level of automation to the process [5]. Thus, to reach this goal, it is necessary to formalize structural and behavioral aspects of use case specifications [2], [6], [7].

One of the resources that have been generating interest are Domain-Specific Languages (DSL). Although limited in scope, they define a communication standard between engineers and domain specialists. They can also help minimize natural language uncertainty and ambiguity. Readability, understandability and productivity are also fundamental characteristics to justify the use of DSL to describe use cases [8], [9], [10].

In this paper we propose and implement an external DSL called Language of Use Cases to Sequence Diagram (LUCSED), which defines standards of a language which allows requirement analysts to specify textual use cases. We also propose a tool called LUCSEDTool which comprises automatic generation of use case, class, and sequence diagrams from the specification. The tool maps the specification following language rules for the Extensible Markup Language Metadata Interchange (XMI) input standard, supported by Unified Modeling Language (UML) modeling software, such as Astah [11] and others.

The remainder of this article is structured as follows. Section 2 briefly describes some of the relevant related work developed in the last two decades. Section 3 presents our proposed approach, highlighting the main grammar rules in LUCSED, the sentence patterns supported by the language and the artifact generation process. We present and discuss our results in Section 4. Finally, we conduct a conclusive analysis and state our final considerations.

## 2. Related Work

In the beginning of the past decade, [12] proposed a set of rules to normalize textual use case specification. Following this standard, analysts can infer which classes, objects, associations, attributes and operations belong to a use case and generate sequence diagrams from this information. However, this is done manually instead of automatically, since no tool to test the proposed standard has been implemented, relying instead on specialist knowledge.

A few years later, [13] proposed a solution to explore the most common problems in use case modeling, showing inconsistencies between use case models and their textual specifications. Later, [14] presented a meta-model to describe textual use cases. It defines a textual representation of use case behavior, easily understood by readers who do not have full command the subject. To model use cases narratives, they developed the Narrative Use Case Description Toolkit for Evaluation and Simulation (NaTiULS) tool.

The work [15] proposed and implemented a tool called Procasor to automatically generate executable code from use case specifications. Similarly to our work, they defined a standard to specify textual use cases in a format recognized by their tool, but they did not generate UML models, and LUCSEDTool does not generate executable code. In [4], authors present a language for use case specification based on Xtext and called SilaReq. From use cases, the tool generates domain models, a list of system operations, a UML use case model, and state, activity and sequence diagrams. In the following year, the same author proposed dividing specifications into different abstraction levels, since use cases are used by people in different roles with different needs during software development, from end users, requirement engineers and business analysts, to project engineers, developers and testers.

In the papers [16], authors proposed and implemented a tool to automatically generate sequence diagrams from use case specifications written in the English language. The solution uses the natural language parser Stanford Parser [The Stanford Natural Language Processing Group] [17] to identify objects and interactions among them from use case specifications. The parser analyzes sentences and classify words into adjectives, adverbs, articles, pronouns, nouns, verbs, etc. Therefore, the solution ignores situations in sequence diagrams such as combined fragments and messages to self, and does not generate other UML models.

In the following year, the work [18] proposed an approach called AToucan, based on existing solutions, to automatically generate UML analysis models comprising class, sequence and activity diagrams from a use case model. They also used natural language specifications (English) and used Stanford Parser [17] to map to specifications.

However, natural language is free, ambiguous and defines no team communication standard, making automatically generating artifacts, and consequently traceability between specification, model and source code, very difficult.

Conversely, properly designed domain-specific languages, unlike natural languages, establish a common language to be used by all team members, and their formality standardized communication between stakeholders [19], [20].

Additionally, DSL allows solutions to be expressed at application domain level, enabling business analysts to understand, validate, change, and even develop features using the language. We can also highlight that domain specialists and software engineers are already used to programming language formality, and this reduces language learning time and optimizes resource reuse [5], [21].

## 3. Proposed Solution

Our proposed DSL (LUCSED) contemplates use case detailing and along with LUCSEDTool enables the automatic generation of UML diagrams in requirement-oriented software processes, following object orientation principles and the Model-View-Controller (MVC) architectural model.

LUCSEDTool is a support tool used to map relevant information in use case detailing into an XML input standard, recognized by UML modeling software. It is also able to generate artifacts directly in the Astah format, and if users already have Astah installed in their computers, they can choose to open the diagram in Astah in the correct format. LUCSEDTool is available for download at https://github.com/assimiranda/LUCSEDTool.

The conversion of use case specifications into UML diagrams follows the process shown in Figure 1. The process consists in mapping textual use cases written in the LUCSED language into object oriented models, specifically use case, classes and sequence diagrams. Note that a possible subsequent stage is the automatic generation of model source codes, since most modeling tools are capable of generating source code from UML models.

![](img/c6b1bfa9df48bd78e0ae00d345623c12_265_0.png)

Fig. 1: LUCSED-to-UML transition

When designing the DSL, we sought to follow a set of relevant requirements, to achieve features like simplicity and objectivity, in order to offer a clear and self-explanatory syntax which would help reduce language learning time.

LUCSED use case detailing was based on the template proposed by the unified software development process OpenUP (Open Unified Process) [22]. Thus, the specification is composed by the following attributes: use case name, brief description, actors, basic and alternate flows, main scenarios, pre-conditions, post-conditions, and special requirements and extension points, as shown in Figure 2. The highlighted words are reserved words in the proposed DSL.

The original template was focused on natural languages, which do not require any standardization and usually are not bound by any restrictions. They also present syntactic phenomena which would culminate in semantic imprecision, making use case process automation more difficult. So, to correctly map detailed use cases into class and sequence
