
Figure 1. An example of persuasion on the Web

![](img/cb34da926220bc9a2225f5ac7bf373c8_282_0.png)

for a product are given: (1) the Premium Download option is commercial but a user does not have to wait and (2) the Free Download option is free but the user has to wait for the timer to expire.

To draw attention of the user (and thereby, hopefully, persuade the user) to select (1), there is distinctive use of positioning (relative location of buttons) and typography (size and color of button labels, color contrast between foreground and background) to clearly differentiate (1) from (2).

## Comparison of Persuasion, Coercion, and Deception: Example

It can be noted that persuasion, coercion, and deception are not synonymous. For the purpose of illustration, consider the following example. Let WA1 and WA2 be two Web Applications such that WA1 is managed by person P1 at a non-profit educational institution and WA2 is owned by person P2 at a commercial bookstore. Furthermore, let there be a book B whose title and corresponding hyperlink L are present on a resource R1 on WA1. The Uniform Resource Locator (URL) of L points to a resource R2 on WA1 that includes the description of B and the means of purchasing it. If a user U voluntarily visits R1 from R1 through L, then there is no persuasion, coercion, or deception. However, L may also include the details on referral that upon purchase of B by U benefit not only P2 but also P1. This is an example of persuasion but neither coercion, nor deception. P1 could 'impose' a visitation of R2 from R1 by R2 by some means such as using the Hypertext Transfer Protocol (HTTP) Refresh Header. This is an example of coercion but neither persuasion, nor deception. P1 could

further 'conceal' from U the URL of L by some means such as using a client-side script. This is an example of deception but neither persuasion, nor coercion.

In some cases, however, the boundary between persuasion, coercion, and deception can become blurred. For example, an anti-virus software S presents a dialog D that notifies the user of its expiry. D gives the user options to renew subscription immediately or to be reminded again in the future. However, D does not give the user an option not to be reminded again in the future or not to renew subscription to S. This is an example that borders on persuasion and coercion.

## Addressing Credibility of Web Applications

The issue of the credibility of Web Applications has garnered attention in recent years, and has culminated into both theoretical and empirical studies (Danielson, 2006; Fogg, 2003b; Lazar, Meiselwitz, & Feng, 2007; Wathen & Burkell, 2002). These efforts, particularly the surveys, have highlighted both the breadth and depth of the concern for the credibility of Web Applications by their users as well as reinforced the need to address it.

However, these initiatives are limited by one or more of the following aspects: the treatment is prescriptive rather than constructive, and therefore inadequate for Web Engineering; the discussion on credibility is not within the context of any development process; the approach towards ensuring and/or evaluating credibility is not systematic; in addressing credibility, the focus is exclusively on the quality of information even though other
Table 1. A taxonomy of credibility

| Credibility |
| --- |
| Active Credibility | Passive Credibility |
| Surface Credibility | Experienced Credibility | Presumed Credibility | Reputed Credibility |

properties of a software system can be relevant; the proposed means for ensuring credibility is singular (for example, only broad guidelines); and feasibility of the means is not taken into consideration.

The aforementioned issues have been attended to recently. In this chapter, previous work (Kamthan, 2007; Kamthan, 2008c) is extended in part and situated in a larger context of credibility engineering.

## TOWARDS A SYSTEMATIC APPROACH FOR UNDERSTANDING AND ADDRESSING ACTIVE CREDIBILITY OF WEB APPLICATIONS

In this section, a classification of credibility is proposed and a specific class, namely the Active Credibility, is addressed in some detail.

### A Classification of Credibility

The concept of credibility can be classified (Fogg & Tseng, 1999; Kamthan, 2007; Kamthan, 2008c) based upon the types of consumer interactions with a Web Application. A consumer could consider a Web Application to be credible based upon direct interaction with the application (Active Credibility), or consider it to be credible in absence of any direct interaction but based on certain predetermined notions (Passive Credibility).

There can be two types of Active Credibility, namely Surface Credibility, which describes how much a consumer believes a given Web Application based on simple inspection, and Experienced Credibility, which describes how much a consumer believes a given Web Application based on first-hand experience in the past. For example, the Surface Credibility of a shopping system may be perceived as high by a consumer upon 'scanning' through the product catalog. However, the Experienced Credibility of the same shopping system may be perceived as low by the same consumer after an experience, such as, selection and purchase of a product from it.

There can be two types of Passive Credibility, namely Presumed Credibility, which describes how much a consumer believes a given Web Application because of general assumptions that the consumer holds, and Reputed Credibility, which describes how much a consumer believes a given Web Application because of a reference from a third party. For example, the Presumed Credibility of an entertainment portal owned by a specific company may be perceived as low by a consumer who has a negative image of business rules and practices of that company. However, the Reputed Credibility of a sports portal owned by a company with a dubious business record may be perceived as high by a consumer (who does not know that portal or the company) due to a recommendation by a relative or indeed by another portal.

The coverage of rest of this chapter is essentially limited to the treatment of Active Credibility. Let C_r be the set of all types of credibility. Table 1 provides a subset of C_r.

### Remarks

It can be noted that neither a given consumer, nor the Web Application are necessarily static, and do change over time. It follows that the cred-
Figure 2. A high-level view of a framework for the active credibility engineering of Web Applications

![](img/cb34da926220bc9a2225f5ac7bf373c8_284_0.png)

ibility assessments of the same consumer and the Web Application at two different times can be different.

The aforementioned types of credibility in Table 1 are not necessarily mutually exclusive in the sense that the existence of one can impact the other. Let for a large number n there be a sequence of Web Applications WA_(1)... WA_(n), t(i) denotes time, that belong to the same genre, say, auction. If collectively the Experienced Credibility of WA_(1)... WA_(n-1) is low with respect to U, then, in turn, this (extensive past experience) can impact the Presumed Credibility of WA_(n) with respect to U.

### Viewpoints of Active Credibility

There are a number of possible views of quality (Wong, 2006) and, for the sake of this chapter, so also are of credibility. A view conforms to a viewpoint. It is evident that not all possible views or viewpoints are equally relevant for practical purposes.

The proposed viewpoint-oriented conceptual framework for the active credibility engineering of Web Applications, hereafter labeled as F_ACE, consists of the following non-mutually exclusive (and therefore non-orthogonal) dimensions: (1) managerial viewpoint, (2) societal viewpoint, and (3) technical viewpoint. It is expected that the managerial viewpoint constrains the scope of the other two viewpoints. Figure 2 provides an illustration of F_ACE.

### Active Credibility of Web Applications: Managerial Viewpoint

From a managerial viewpoint, a Web Application reflects the ideology of the organization that produces and/or owns it. It is this place where all the administrative and executive decisions are cast. In particular, the organizational vision governs the environment in which a Web Application (during its development, operation, and maintenance) resides. It marks the foundation for any organizational obligation to credibility.

The vision that an organization has for its products (such as a Web Application) is directly influenced by its ethical position and practices. Furthermore, ethical concerns have a strong affinity to quality of which credibility is one attribute (Kamthan, 2008a).

The Software Engineering Code of Ethics and Professional Practice (SECEPP) is a recommendation of the ACM/IEEE-CS Joint Task Force on Software Engineering Ethics and Professional Practices that puts forth principles and clauses that software engineers are expected to adhere to. It is possible to adapt SECEPP to Web Engineering in general and to Web Engineers in particular. Based on that, the vision of an organization for its Web Application could be made explicit. As an example, the Unified Process (UP) suggests that a 'vision document' be produced at the inception of a software project. It is within this context where the level of an organization's commitment to credibility is highlighted.
