Metrics can be collected and analyzed at almost any phase of a software life cycle, regardless of the software development life cycle used. For example, a project could measure the number of requirements the software system is intended to satisfy, or, more likely, the number of critical requirements could be measured. During testing, the number of errors found could be measured, with the goal of seeing how this number changed over time. If more errors appear to grow near the scheduled date of release, there is clearly a problem. Ideally, other metrics would have pointed out these problems earlier in the development cycle.

Our view is that metrics should be collected systematically, but sparingly. Our approach is to use the goals, questions, metrics (GQM) paradigm of Basili and Rombach (Basil and Rombach, 1988). The GQM paradigm consists of three things: goals of the process and product, questions we wish to ask about the process and product, and methods of measuring the answers to these questions. The GQM paradigm suggests a systematic answer to the question “which metrics should we collect?”

Typical goals include:

+   - Quantify software-related costs
+   - Characterize software quality
+   - Characterize the languages used
+   - Characterize software volatility (volatility is the number of changes to the software component per unit time)

There are clearly many questions that can be asked about progress toward these goals. Typical questions include the following (we will only list two questions per goal):

+   - What are the costs per project? (This question is used for costs.)
+   - What are the costs for each life cycle activity? (This question is used for costs.)
+   - How many software defects are there? (This question is used for quality.)
+   - Is any portion of the software more defect-prone than others? (This question is used for quality.)
+   - What programming languages are used? (This question is used for languages.)
+   - What object-oriented programming language features are used? (This question is used for languages.)
+   - How many changes are made to requirements? (This question is used for volatility.)
+   - How many changes are made to source code during development? (This question is used for volatility.)

The clarity of these questions makes the choice of metrics easy in many cases. We note that there are several hidden issues that make metrics data collection complicated.