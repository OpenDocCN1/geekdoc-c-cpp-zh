# Figure 3. Example usage scenario

| Users | Tasks | Contexts of use | Satisfaction | Learnability | Efficiency | Reliability |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Account manager | insert new customers in database | training | User should feel that he is in control | How easy this task is to understand | The time it takes to perform this task | No errors should occur while performing this task |
| USAGE PROFILE | | | 1 | 4 | 2 | 3 |

# OVERVIEW OF SALUTA

In Folmer et al. (2004) the SALUTA method is presented. SALUTA is scenario based, that is, in order to assess a particular architecture, a set of scenarios is developed that concretizes the actual meaning of that quality requirement (Bosch, 2000). Although there are other types of architecture assessment techniques such as metrics, simulations, and mathematical models (Bosch, 2000) in our experience with scenario based analysis, we have come to understanding that the use of scenarios allows us to make a very concrete and detailed analysis and statements about their impact or support they require. SALUTA has been derived from scenario based assessment techniques such as ALMA (Bengtsson, 2002), SAAM (Kazman et al., 1994), ATAM (Kazman et al., 1998), and QASAR (Bosch, 2000). Although it is possible to use a generic scenario based assessment technique such as ATAM or QASAR, a specialized technique (such as ALMA) usually provides guidelines and criteria for creating specific scenarios and may lead to more accurate assessment results. To assess the architecture, a set of usage scenarios are defined. By analyzing the architecture for its support of each of these usage scenarios, we determine the architecture's support for usability. SALUTA consists of the following four steps:

+   1. Create usage profile: describe required usability.

+   2. Analyze the software architecture: describe provided usability.
+   3. Scenario evaluation: determine the architecture's support for the usage scenarios, for example, compare the provided with the required usability.
+   4. Interpret the results: draw conclusions from the analysis results.

A brief overview of the steps is given in the next subsections, a more detailed elaboration of and motivation for these steps can be found in Folmer et al. (2004).

# Usage Profile Creation

Existing usability specification techniques (Nielsen, 1993; Hix & Hartson, 1993; Preece et al., 1994) are poorly suited for architectural assessment (Folmer et al., 2004), therefore a scenario profile (Lassing et al., 2002; Bengtsson, 2002) based approach was chosen. Usability is not an intrinsic quality of the system. According to the ISO definition (ISO 9241-11), usability depends on:

+   * The users (e.g., system administrators, novice users).
+   * The tasks (e.g., insert order, search for item X).
+   * The contexts of use (e.g., helpdesk, training environment).