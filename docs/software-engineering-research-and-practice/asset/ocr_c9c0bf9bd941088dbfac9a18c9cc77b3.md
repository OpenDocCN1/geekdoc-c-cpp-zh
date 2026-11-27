For modeling generic data structures, the ArcheER model provides the following types of attributes: ITEM_SINGLE: represents a data structure with a single element; ITEM_LIST: represents a list of data items or values, where each element of this list may assume a value or not, may be referenced by a name and may have an index to indicate its position within the list. ITEM_TREE: models a data structure that is logically represented as a tree; and ITEM_TABLE: defines a data structure with lines and columns, where the line represents the specification of an element, and the column the information value.

# 3.6 ArcheER constraints

A set of constraints aiming at ensuring the uniqueness of the EHR is specified in Object Constraint Language (OCL) [16] notation. Thus, the relationship between demographic and clinical entities and the relationship between demographic and administrative entities of the patient are restricted by two constraints, respectively: Context Clinical Care inv: Health->forAll (ocType=Role) and Context AdminEntry inv: Health->forAll (ocType=Role or OcType=Administrative). Consequently, each instance of entities CareEntry and AdminEntry is related with demographic information of patients only by means of the roles played by the actors. The benefit of defining constraints over these relationships using the concept of roles is that, while actors of a Health domain are modeled as generic entities, their specific characteristics are represented as roles. This ensures the conceptual modeling of the uniqueness of demographic information, since new instances of a given actor are created only through the roles played by him.

In order to model actors, roles and capabilities, we propose four constraints, which are aimed at enforcing the uniqueness of EHR and explained as follows. Constraint Context Actor inv: Actor.allInstances->forAll (ar | self.actor <> ar.Actor implies self <> ar) specifies the actors' uniqueness constraint and enforces that each instance of an actor entity of ArcheER is unique. The constraint Context Actor inv: self.Actor.Role->notEmpty() implies self.Actor.Role->forAll (r1 | self.Role <> r1.Role implies self <> r1) indicates that each actor is not allowed to have two instances with the same role, while Context Role inv: self.Actor.Role-> includes (self.Actor) guarantees that in order to create a new instance of a given role, a corresponding instance of an actor must exist. In addition, the constraint Context Capability inv: self.Role.Cap-> includes (self.Role) defines that, for each instance of the entity Capability, a corresponding instance of the entity Role must exist. Entity Address models the details of each instance of the entity Contact, thus, an instance of entity Address can exist only if there is a corresponding instance of entity Contact. This is enforced by the constraint Context Address inv: self.address-> includes (self.Contact).

The address Administrative may be related to demographic information (i.e. to instances of the entity Demographic) and to clinical concepts as well (i.e. to instances of the entity ClinicalCare). For relationships with demographic

information, a constraint is specified to ensure that this relationship is always established through instances of the entity Role, while for the relationship with a clinical care entity, there must be an entity AdminEntry. The constraint Context Administrative inv: demographic-> forAll (ocType=Role or ocType=AdminEntry) guarantees this.

# 3.7 The ArcheER case tool

ArcheERCASE is a computational modeling tool that builds conceptual data schemas based on ArcheER. It is a graphic design software, not a technology-oriented tool, since both the data schema elaborated using this tool and the configuration metadata of this tool are stored in XML format.

![](bbox=[0.515, 0.285, 0.925, 0.505])

Figure 2. The ArcheERCASE Tool

The main goal of ArcheERCASE is to provide application designers with computer support to assist in the database modeling activities of healthcare applications. Details about ArcheERCASE, including the system prototype architecture, the ArcheERCASE Data Dictionary and the Graphic Module of ArcheERCASE can be found at www.r2asistemas.com.br/ArcheER. Figure 2 depicts the graphic environment of this tool alongside graphic notations.

# 4 Results

# 4.1 Experimental design

To validate ArcheER, we conducted two data modeling experiments with two distinct set of human subjects. In both experiments, nine Brazilian professionals with at least two-year experience in conceptual modeling and database design were asked to build two conceptual schemas to model a problem domain. The experiment is based on a hospital scenario located in Northern Brazil, for urgency care. The full description of the problem domain is available at www.r2asistemas.com.br/archeER.

The goal of this research is not to determine the best conceptual data model for HIS applications, but to better understand some important differences between ArcheER and ER conceptual models.