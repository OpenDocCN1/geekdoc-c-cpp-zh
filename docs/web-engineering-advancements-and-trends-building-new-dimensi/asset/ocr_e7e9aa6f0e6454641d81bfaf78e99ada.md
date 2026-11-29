framework is used on or other qualities such as maintainability and flexibility. Some patterns do not exist or are not relevant for a particular domain. Some patterns may share similar implementations across different domains these patterns can be described in a generic fashion.

# Research issue

Our framework is a first step in illustrating the relationship between usability and software architecture. The list of architecturally sensitive usability patterns and properties we identified are substantial but incomplete, it does not yet provide a comprehensive coverage of all potential architecturally sensitive usability issues for all domains. The case studies have allowed us to refine and extend the framework for the domain of Web-based enterprise systems, and allowed us to provide detailed architectural solutions for implementing these patterns and properties (based on “best” practices).

# Qualitative Nature of SAU Framework

Problem: Relationships have been defined between the elements of the framework. However, these relationships only indicate positive relationships. Effectively, an architect is interested in how much a particular pattern or property will improve a particular aspect of usability in order to determine whether requirements have been met. Being able to quantify these relationships and being able to express negative relationships would greatly enhance the use of our framework.

Example: The wizard pattern generally improves learnability but it negatively affects efficiency. Until now it is not known how much a particular pattern or property improves or impairs a particular attribute of usability, for example, we only get a qualitative indication.

Causes: Our framework is a first step in illustrating a relationship between usability and software architecture. Literature does not provide us with quantitative data on how these patterns may improve usability.

Solution: In order to get quantitative data, we need to substantiate these relationships and to provide models and assessment procedures for the precise way that the relationships operate. However, we doubt whether identifying this kind of (generic) quantitative information is possible. Eventually we consider putting this framework in a tool and allow architects and engineers to put weights on the patterns and properties that they consider to be important.

# Scenario Evaluation

# Evaluation Is Guided by Tacit Knowledge

Problem: The activity of scenario evaluation is concerned with determining the support the architecture provides for that particular usage scenario. The number of patterns and properties that support a particular usability attribute required by a scenario, for example, learnability, provide an indication of the architecture’s support for that scenario, however, the evaluation is often guided by tacit knowledge.

Example: For example, in the E-Suite case, the following scenario was affected by four usability patterns and six usability properties. The scenario requires high values for learnability (4) and reliability (3). Several patterns and properties positively contribute to the support of this scenario. For example, the property consistency and the pattern context sensitive help increases learnability as can be analyzed from Figure 2. By analyzing for each pattern and property, the effect on usability, the support for this scenario was determined. However, sometimes this has proven to be difficult. How much learnability improving patterns and properties should the architecture provide for deciding whether this scenario is supported?

Cause: Although SALUTA provides the steps for identifying the support, determining whether a scenario is accepted or rejected is still is very