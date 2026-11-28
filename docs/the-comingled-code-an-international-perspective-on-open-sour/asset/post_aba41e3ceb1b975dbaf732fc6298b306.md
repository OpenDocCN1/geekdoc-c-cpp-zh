
## Table 3.3
### Distribution of code contributions by developer type and receiving project characteristics (in percent)

| Receiving projects | Highly restrictive | Unrestrictive | Mixed |
|---|---|---|---|
| License type | | | |
| Highly restrictive | 66.8 | 26.9 | 1.2 |
| Restrictive | 21.0 | 23.2 | 28.3 |
| Unrestrictive | 12.3 | 49.9 | 30.5 |

projects on which they work). This yields four developer categories: highly restrictive, unrestrictive, mixed, and anonymous (i.e., with no registration). They investigate how the pattern of contributions from each developer type varies with the license type and other characteristics of projects.

The central empirical finding by Belenzon and Schankerman is that developers strongly “sort” on a variety of observed project characteristics, which suggests that software developers are heterogeneous with respect to their motivations. Highly restrictive developers (i.e., those registered to contribute to highly restrictive projects) almost exclusively contribute to projects with highly restrictive licenses, suggesting that these are motivated by the ideology of the open source movement. Unrestrictive developers primarily contribute to projects with unrestrictive (more commercial) licenses, which suggests that they are going to where reputation gains are likely to be obtained. They are also likely to contribute to larger projects and to those that are sponsored by corporations, again suggesting career concerns. Finally, restrictive developers are much more likely to contribute to projects aimed at end users (e.g., computer games), whereas unrestrictive developers target developer-oriented (programming tool) projects. Again, we might anticipate the latter to be more likely to attract programmers interested in displaying their talents to prospective employers.

These results are reported in table 3.3. This table reports the distribution of code contributions by developers of different types. (The authors exclude contributions by developers who are members of the receiving project, as we might expect that people would disproportionately contribute to projects where they are members.) The table presents the distribution of contributions by three types of developers:

- Highly restrictive—developers who are only members of projects with highly restrictive licenses.
- Unrestrictive—developers who are only members of projects with unrestrictive licenses.
- Mixed—developers who are members of both highly restrictive and unrestrictive projects.

The table reveals that the first type of developer is far more likely to contribute to projects with highly restrictive licenses, while the second type favors unrestricted projects. These are consistent with the argument that these types differ strongly in their preferences.

While there are no formal employment contracts between contributing developers and open source projects, the project license is itself a contract governing the subsequent use and openness of the contributed software code. Thus Belenzon–Schankerman’s paper can be viewed as a contribution to the empirical literature on motivation and contracts, in that they show that contract design has strong sorting effects. In that paper, the contract choice is treated as something determined elsewhere (in the language of economics, exogenous). Lerner and Tirole (2005) study the choice of open source license, arguing that the relevant trade-off is between greater proprietary control with the more commercial, unrestrictive licenses and a potentially greater pool of contributors with more restrictive licenses. The sorting effects of the project license play a central role in their theory, and the Belenzon–Schankerman results provide econometric evidence supporting that perspective.

We will revisit the question of how firms interact with open source software—both in their roles as developers and distributors—in chapter 4, when we examine the question of what economic factors drive the creation of open source. We will present evidence that around the world, firms are intimately involved with the creation of open source programs. Moreover, far from being segregated from the remainder of the activities of the corporation, in many cases there is mixing between open source and proprietary code.

When we turn to considering the demand for open source products in chapter 5, we will again visit this territory. In particular, our survey results will highlight the fact that many software users of all types mix proprietary and open source programs. In addition to highlighting this phenomenon, we will discuss why this mixing is commonplace.

## Ongoing Challenges

At the same time the movement has faced a number of challenges. We will highlight three of these here: the proliferation of projects, frequently in competing variations, the patenting of software, and the development of products for high-end users.

One issue that has emerged in a number of open source projects is the potential for programs splintering into various variants. In some cases passionate disputes over product design have led to the splintering of open source projects into different variants. Examples of such splintering are the Berkeley Unix program and Sendmail during the late 1980s.

More generally, most open source projects struggle to get a “critical mass” of contributors. Most projects have only a very small number of contributors: for instance, the analysis of tens of thousands of projects on SourceForge alluded to above suggests that the mean project only has three developers registered to write code for the project. It appears the distribution of contributors, and the number of contributions they make, is very skewed: a small number of projects account for the overwhelming amount of activity.

Thus the inherently entrepreneurial nature of the open source process can make the successful management of a project a daunting challenge. For the typical founder of an open source project, the experience is very different from that of Linus Torvalds, where the world beat a path to his project soon after he announced Linux’s creation. Rather, it is a struggle to get the attention of programmers and users alike.

A second challenge, which instead has sprung up largely from outside the industry, is software patents.6 This issue was first brought to the community’s attention with the litigation launched by the SCO Group, which holds to (at least partial) rights to UNIX (acquired from Novell, who in turn had purchased them from AT&T). Beginning in 2003, the firm initiated a series of lawsuits against, among others, AutoZone, DaimlerChrysler, IBM, and Novell, alleging that they were violating SCO’s intellectual property by contributing to or using Linux.7 The allegedly detrimental impact of software patents on open source was also a frequently invoked reason for opposing software patents in the ongoing debate in the European Parliament on this question.8

6. In this section we will avoid discussing the highly contentious and unsettled question of the economic impact of software patents more generally: for more on this topic, see, for instance, Bessen and Hunt (2003), Caillaud (2003), Graham and Mowery (2003), Hahn and Wallsten (2003), and Noel and Schankerman (2006).

Software patents create the possibility of holding up software producers. In the case of commercial software, individuals and companies that do not produce software themselves (e.g., hardware manufacturers and software users) but hold a software patent can try to obtain royalty payments from software vendors. (Large software vendors are less likely to engage in such behavior against each other, as they have accumulated patent portfolios that they can use for retaliatory purposes.)

The status of software patents was thrown into uncertainty by the ruling of the Court of Appeals for the Federal Circuit in the In re Bilski case in October 2008.9 In a 9–3 decision the court upheld a ruling made by the Board of Patent Appeals and Interferences that denied a patent for a method of hedging in commodities trading developed by Bernard Bilski and Rand Warsaw. While disallowing this patent, the court made clear that business-related processes such as some software programs will still be patentable. In particular, it indicated that it would disallow patents where every step of the claimed process may be performed entirely in the human mind, rather than needing to rely on a specialized machine: “of course, a claimed process wherein all of the process steps may be performed entirely in the human mind is obviously not tied to any machine and does not transform any article into a different state or thing. As a result, it would not be patent-eligible.” Press commentaries after the decision highlighted that the extent to which software decisions could still be patented and the status of existing awards were all uncertain, particularly in the light of the decision of the Supreme Court to review this decision.

Open source software is vulnerable in a different way. After all, the code is free of charge and the contributors hardly solvent for the most part, so attempting to collect royalties is not a powerful incentive.
