Figure 4. An exemplar of the Web as a unifying environment for the process workflow artifacts, the corresponding Web Application, and the patterns used therein

![](bbox=[0.27, 0.175, 0.7, 0.35])

benefits and drawbacks of agile and disciplined approaches to development have been pointed out and a heterogeneous combination that balances agility and discipline is suggested (Boehm & Turner, 2004).

The adoption of any process model for the development of a Web Application and the realization of the activities recommended therein will evidently depend on the organizational process maturity. These can be determined by the appropriate level in the Capability Maturity Model for Software (CMM), by the assessment based on the Excellence Model of the European Foundation for Quality Management (EFQM), or the deployment of ISO/IEC 15504 series of standards. For the sake of this chapter, PMM-WA Level 1 (especially Sub-Level 2 for a later illustration) and Levels 2–4 are also relevant.

# Identifying and Organizing Quality Concerns in a Model

From a semiotics (Shanks, 1999) viewpoint, a representation of a Web Application can be viewed on six interrelated levels: physical, empirical, syntactic, semantic, pragmatic, and social. In this section, the discussion is restricted to the pragmatic level where the interest is in the utility of a representation to its stakeholder(s).

# Stakeholders of a Web Application

Using a systematic approach (Sharp, Galal, & Finkelstein, 1999), two major classes of stakeholders can be broadly identified: a producer (that can have sub-classes such as a owner, manager, or engineer) is the one who is responsible in different ways at different times at different stages of the Web Application, and a consumer (that can have sub-classes such as a novice and expert end-user) is the one who interacts the Web Application for some purpose.

For the sake of this chapter, a user and an end-user are interchangeable. Figure 5 depicts this classification of stakeholders in a UML Class Diagram.

There are patterns to assist in the aforementioned role-based stakeholder classification. Following the DOMAIN EXPERTISE IN ROLES pattern (Coplien & Harrison, 2005), the stakeholder classification is based on the role of a stakeholder in relationship to a Web Application. For example, both the engineer and the end-user could be the same person, but their roles with respect to the Web Application are different. The number of roles is kept to the necessary minimal by using the FEW ROLES pattern (Coplien & Harrison, 2005). The stakeholders can themselves be related in different ways; however, this aspect is suppressed.