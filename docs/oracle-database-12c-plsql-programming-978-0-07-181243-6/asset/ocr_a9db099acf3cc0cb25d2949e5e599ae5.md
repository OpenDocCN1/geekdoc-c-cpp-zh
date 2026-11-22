Metrics should be reported to the unit, peer units, and stakeholders. Costs associated with implementing and managing data governance should become a cost of all Profit/loss units, and costs should be billed to individual cost centers on an accounting period-by-period basis.

# Data Governance Reports

Reports for compliance should be measured two ways. One should ensure the process stability and the other the process improvement. Process improvement should be measured by monitoring compliance against an annual unit goal. Data governance reports should ensure both process stability and process improvement.

Compliance and noncompliance with the company or corporate standard should be reported.

Compliance should be rewarded by the compensation model, and, by extension, noncompliance should be punished by the compensation model and subject to potential disciplinary action.

Open access to metric information should be available to DBAs, DBEs, and their managers, but that access should be closely guarded. The data should measure actual performance against individual types of security vulnerabilities.

# Data Governance Remediation

The data governance unit should develop and deploy tools that enable individual DBAs and DBEs to evaluate and fix any security vulnerability. Failure during periodic metric collection should lead to the engagement of the data governance unit as a mentor in acquiring and maintaining database security skills.

# Developing a Culture of Data Governance

Developing a culture of data requires teaching staff about security and explaining the costs and benefits of the corporate data governance program. Like any change management process, developing a culture of data may require an internal marketing campaign and an initial award system for early adopters of the new security standards.

Initial awards, such as payment in cash or kind, are one type of incentive to adopt new security standards. Over time, you can also use punishment/fear (such as a salary deduction for noncompliance) and compensation (for example, by measuring compliance with data governance procedures among distinct internal groups).

The Chief Information Security Officer should be the person who is responsible for using the summary report information to motivate groups and to report compliance/noncompliance to executive management.

While changing an organization's general IT culture is a large and complex process, the return on investment is generally very positive. Likewise, it's imperative to secure the data from intrusive attacks, and failure to do so isn't an option.

# SQL Tuning

SQL tuning is the process of examining how well a SQL statement runs and making necessary adjustments if it doesn't run well. You have little to do when the SQL statement runs well in very little time and sometimes much to do when the SQL statement doesn't perform well.

To demonstrate SQL tuning, this section works with a single query that has multiple joins—two inner joins and one outer join. While Oracle's cost-based optimization (CBO) constantly keeps track of the data so that CBO can enable optimal join patterns, the developer's understanding of the data often drives the approach to interaction and choice of indexes. Indexes often ensure optimal access to data, but sometimes they can work against optimal access.

SQL tuning may involve either optimizing queries or suboptimizing queries. Optimization typically is the goal for queries that will run in an online transaction processing (OLTP) or online