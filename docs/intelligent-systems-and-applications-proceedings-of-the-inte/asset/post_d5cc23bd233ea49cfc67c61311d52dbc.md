
- 1. Each specific life cycle phase.
- 2. Providing information to support decision making in project management.

![](img/207b1156b3e1975e9436d1783250becc_1808_0.png)

Fig. 1. An empirical procedure to progressively construct regression cost prediction models.

## 3.1 Determine outcomes for prediction

The major purpose of model is to predict the concerned outcomes and increase confidence in a business and resource setting. The results of models shall successfully indicate valuable information for decisions making. Generally, the most concerned issues of software management such as business objectives, the information needs for software management and process improvement can be selected as the target of prediction. It is beneficial for managers to attain useful information in business decisions making such as revenue, customers' satisfaction, production cost. Understanding business strategies and organizational performance objectives is helpful to obtain sponsorship from high level managers. Different concerns can be determined as predicted outcome in software management including project management, product quality, process management activities that related to the success of software project.

In this paper, the objective of management is assumed to estimate and control the project cost more accurately during the period of development. Software organizations want to know how much budget they need and whether there is a need to take action to reduce cost of project development. With respect to business strategy and management objectives, the predicted outcomes of model are the project cost of each development phase and project completion. We applied earned value management (EVM) to objectively manage project budget, cost and schedule. In EVM method, the primary elements that used to measure project including planned value (PV), earned value (EV) and actual cost (AC).

## 3.2 Determine controllable factors

Controllable factors imply that a software project or product has direct or indirect influence over the factors during the development lifecycle. It is important concept for further analyzing the effects produced by the factors on the outcomes and those that are controllable by projects or organization. Software organizations develop model not only for predicting future performance but also for improving current status to achieve intended objectives. For obtaining effective factors that affect predicted outcomes, literature researches and questionnaire survey/expertise meetings are supposed to be held to determine possible controllable factors related to project cost.

Questionnaire survey: Software development is a complex process with many interactive factors throughout the lifecycle phases. For selecting effective factors that affect cost, we decided to investigate possible factors from experienced peoples as preliminary candidates. The intention of questionnaire survey is to narrow down the scope of factors through the experience of professional people who have been involved to software development and management. The respondents are employees from five software companies with CMMI ML3 certificate to investigate possible factors based on their own software experiences. With consideration of software characteristics and cost effectiveness, we performed paper researches to design questionnaire. The cost factors can be divided into four types including product factors, computer factors, personnel factors and project factors [15]. The researches show that organizations typically focus on critical dimensions such as people, procedures and methods, and tools and equipment to improve performance and processes [6, 16]. For attaining more effective cost factors, we categorized questionnaire recipients into 4 groups (people, process, technology and tool) and designed detail items related to cost estimation and project management.

- Questionnaire recipients: 4 categories including 44 questions.
- Question respondents: Managers (9%), Project managers (28%), system engineers (9%), requirement engineers (10%), analysis and design engineer (14%), programmer (24%), testing engineer (2%) and supporting engineer (4%).

The reliability of this questionnaire survey is with 90% confidence level. The questionnaire result shows up top 10 important factors that related to project cost (Table 1). The respondents are experienced people in software development with average experience of 6.85 years. Interesting to note is that most respondents rated “Clear definition of requirements” as the most important factor to project cost.

### Table 1. The preliminary candidate factors resulted from questionnaire survey

| Ranking | Item |
|---|---|
| 1 | Clear definition of requirements |
| 2 | Management capability of project leader |
| 3 | Loyalty of project members |
| 4 | The status of requirement changes |
| 5 | The status of staff turnover |
| 6 | Domain experience |
| 7 | Process for managing requirement change |
| 8 | Productivity of project members |
| 9 | Complexity of requirements |
| 10 | The integrity of requirement validation |

**Controllable factors:** The result in Table 2 shows that requirements and experienced people are the most critical aspects that affect project cost. The factors selected must be controllable and measurable and can be used to predict cost in all phases of project development. For project management consideration, the factors with global effect across the overall project and lifecycle phase are appropriate options for modeling. Comparing candidate items with measurement plan and organizational measurement repository to find suitable measures, five controllable factors, namely, staff turnover rate, requirement size, complexity, domain experience, requirement volatility, are determined used for constructing cost models. The initial formula for cost model is shown as follows:

Cost = F(Staff turnover rate, Requirement size, Complexity, Domain experience, Requirement volatility)

### Table 2. The selected factors for constructing cost model

| Outcome(Y) | Controllable Factors(X) |
|---|---|
| Cost=F(X1, X2,X3, X4, X5) | X1=Staff Turnover Rate |
| | X2=Requirement Size |
| | X3=Requirement Complexity |
| | X4=Domain experience |
| | X5=Requirements volatility |

## 3.3 Specify measures

A clear operational definition of controllable factor is essential for measurement to describe how the factors will be measured in practice. Operational definitions are described in precise and unambiguous terms to present measure in simple and accurate way [17]. The specification of operational definitions is used to address measure including indicators, data collection method, units of measure and analysis rule. Factors can be specified either in base or derived measure depending on the information need of measurement. Through the clear measurement specification, factors are transformed from conceptual level to measurable metrics for modeling (Table 3.).

### Table 3. Operational definition for predicted outcome and controllable factors

| Category | Measure | Measure definition |
|---|---|---|
| Outcome | Cost: F(X1,X2,X3,X4,X5) | Actual cost of each phase in project development |
| Controllable factors(X) | X1: Staff Turnover Rate | Numbers of Turnover / Staffs |
| | X2: Requirement Size | UCP of project |
| | X3: Complexity | Average(Complexity of UUCP) |
| | X4: Domain experience | Average(Experience of project team in software engineering) |
| | X5: Requirements volatility | Requirement changes / requirements |

- UCP: Use Case Point
- UUCP: Unadjusted Use Case Points

## 3.4 Determine modeling method

Regression model is an application of statistical techniques. The well-known statistical methods for carrying out regression analysis such as linear regression, multiple regressions and logistic regression are used to analyze the relationship between response variables with controlled variables [18–19]. The data type of variables will affect the selection of statistical techniques for modeling. Based on the data type of variables, multi-regression method is the suitable modeling technique to establish cost PPM according to the selection criteria as follows.

- 1. Based on data characteristic to select regression method: the predicted outcome and control factors are continuous data type, it is the appropriate to select correlation regression modeling method (Figure 2 (a)).
- 2. Based on numbers of variables to determine detail regression type: there are 3 regression types that can be applied in correlation regression modeling method. Due to the data type of outcome and control factors, multi-regression is the suitable modeling technique for establishing cost PPM (Figure 2 (b)).
