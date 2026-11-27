
## Enterprise Architecture of PPDR Organisations

W. Müller

Fraunhofer IOSB Institute of Optronics, System Technologies and Image Exploitation 76131 Karlsruhe, Fraunhoferstraße 1 GERMANY

## Abstract

The growing number of events affecting public safety and security (P&S) on a regional scale with potential to grow up to large scale cross border disasters puts an increased pressure on organisation responsible for P&S. In order to respond timely and in an adequate manner to such events Public Protection and Disaster Relief (PPDR) organisations need to cooperate, align their procedures and activities, share needed information and be interoperable.

The paper at hand provides an approach to tackle the above mentioned aspects by defining an Enterprise Architecture (EA) of PPDR organisations and a System Architecture of next generation PPDR communication networks for a variety of applications and services on broadband networks, including the ability of inter-system, inter-agency and cross-border operations.

Keywords: Enterprise Architecture, Public Protection & Disaster Relief, NAF, OSSAF, System Architecture

## 1 Introduction

Public Protection and Disaster Relief (PPDR) organisations are confronted with a growing number of events affecting public safety and security. Some of these events expand from a local to a regional and to an international scale, while others affect from beginning multiple countries. As a consequence, the pressure on PPDR organisations to be able to cooperate in order to respond timely and adequately to such events increases. The need of cooperation demands for aligned procedures and interoperable systems which allows timely information sharing and synchronization of activities. This in turn requires that PPDR organisations come with an Enterprise Architecture on which the respective System Architecture is built. The Safety & Security Architecture Framework (OSSAF) provides a framework and Approach to coordinate the perspectives of different types of stakeholders within a P&S organisations. It aims at bridging the silos in the chain of commands and on leveraging interoperability between PPDR organisations. In [1] a methodology was presented, which is based on the Open Safety & Security Architecture Framework (OSSAF) framework [2] and provides the modeling vocabulary for describing a PPDR Enterprise Architecture.

In [3] the process of developing an Enterprise Architecture for PPDR organisations has been described.

The paper at hand presents the results so far of an on-going research being conducted by the research project SALUS (Security And Interoperability in Next Generation PPDR Communication Infrastructures) regarding the PPDR Enterprise Architecture and the System Architecture of a next generation communication system for PPDR organisations.

## 2 Related work

The goal of Enterprise Architecture design is to describe the decomposition of an enterprise into manageable parts, the definition of those parts, and the orchestration of the interactions between those parts. Although standards like TOGAF [5] and Zachman [4] have developed, however, there is no common agreement which architecture layers, which artifact types and which dependencies constitute the essence of enterprise architecture.

[7] defines seven architectural layers and a model for interfacing enterprise architectures with other corporate architectures and models. They provide use cases of mappings of corporate architectures to their enterprise architecture layers for companies from the financial and mining sector.

A layered model is also proposed by [10]. The authors propose four layers to model the Enterprise Architecture: A Strategy Layer, an Organizational Layer, an Application Layer, and a Software Component Layer. For each of the layers a meta-model is provided. The modeling concepts were developed for sales and distribution processes in retail banking.

MEMO [11] is a model for enterprise modeling that is based on an extendable set of special purpose modeling languages, e.g. for describing corporate strategies, business processes, resources or information. The languages are defined in meta-models which in turn are specified through a common meta-metamodel. The focus of MEMO is on the definition of these languages and the needed meta-models for their definition.

The Four-Domain-Architecture [8] divides the enterprise into four domains and tailors an architecture model for each. The four domains are Process domain, Information / Knowledge domain. Infrastructure domain. Organization domain. Typical elements for each domain are also provided. The authors also provide proposals how to populate the cells of the Zachman framework with architectural elements.

The Handbook on Enterprise Architecture [9] provides methods, tools and examples of how to architect an enterprise through considering all life cycle aspects of Enterprise Entities in the light of the Generalized Enterprise Reference Architecture and Methodology (GERAM) framework.

None of the papers addressing Enterprise Architectures covers the special needs of PPDR organizations with their need on timely cooperation, alignment of procedures, and interoperability needs across different organizations.

The methodology proposed in [1] for the development of Enterprise Architecture of PPDR organisations, in general and for SALUS specifically, uses NATO Architecture Framework (NAF) [6] as the modeling vocabulary for describing the OSSAF perspectives and views where suitable. The NAF views are modeled with the different elements of the Unified Modeling Language (UML).

The meta-model of the NAF used for the PPDR EA development, together with a description of the core concepts and their relationships has been provided in [Mueller, Reinter]. Also there the tailoring of NAF views for PPDR EA development has been described; especially the strategic and operational perspectives of the OSSAF model (see also Figure 1).

## 3 SALUS EA for PPDR organisations

### 3.1 The SALUS Enterprise Architecture development approach

The SALUS Enterprise Architecture has been designed based on the OSSAF. The OSSAF [2] provides a framework and approaches to coordinate the perspectives of different types of stakeholders within an organisation. It aims at bridging the silos in the chain of commands and on leveraging interoperability between PPDR organisations. One can distinguish the strategic, the operational, the functional, and the technical perspective.

Since SALUS is addressing Security and interoperability in next generation PPDR communication infrastructures and not all aspects of PPDR organisations, there is a need for tailoring the Enterprise Architecture development and its artifacts to SALUS use cases. For SALUS only those artifacts of an Enterprise Architecture are relevant which influence the technical development of communication infrastructures. Thus, a funding model of the PPDR organisation (the “PPDR as an Enterprise”) or a specific organisation chart of the PPDR organisation or a concrete product configuration used by the PPDR organisation in its daily operations were not in the scope of SALUS. The Enterprise Architecture Components addressed in SALUS are the ones highlighted in Figure 1.

Figure 1: Perspectives and views of an OSSAF-based Enterprise Architecture addressed in the SALUS EA.

![](img/c6b1bfa9df48bd78e0ae00d345623c12_144_0.png)

Figure 2: PPDR Capabilities relevant with respect to communication infrastructures

![](img/c6b1bfa9df48bd78e0ae00d345623c12_145_0.png)

### 3.2 The SALUS Enterprise Architecture

The methodology proposed in [1] for the development of enterprise architecture of PPDR organizations is using the approach of capability based planning. One can understand a Capability according to [1] as:

"An ability that an organization, person, or system possesses. Capabilities are typically expressed in general and high-level terms and typically require a combination of organization, people, processes, and technology to achieve."

Using this approach, the following SALUS Enterprise Architecture Capabilities were identified: the capability to protect the public and the citizens - Public Protection; the capability to conduct a mission in an integrated way - Integrated Mission Conduction; and the capability to protect the own forces - Force Protection (see also Figure 2).

The SALUS capabilities also rely on others, like assessing the development of a crisis or the capability to coordinate and cooperate, which in turn depend on the capabilities to generate and maintain the situation awareness. Indeed, for situation awareness capabilities to exchange and share information within an organisation or agency and between organisation and agencies. The exchanging and sharing information capabilities rely on the capability to provide communication connectivity, which is the main capability implemented by the SALUS project.

The capability providing communication connectivity enables the various PPDR operational nodes, like the command and control centers of the different command levels, such as strategic, tactical, and operational on the field, to communicate with each other, exchange information and thus cooperate in order to handle a crisis and to protect the citizens (see Figure 3).

From a functional perspective, SALUS provides a series of services needed for the capabilities to generate and to maintain situation awareness, to provide access to common information infrastructure services and to provide
