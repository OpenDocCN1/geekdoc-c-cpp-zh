# 2.2.3 Default Risk Thresholds

JMP Clinical ships with the Default Risk Threshold data set so that you can begin performing your RBM analyses as soon as possible, and to assist with developing your own risk threshold data sets. Table 2.5 on page 44 presents the variables for which thresholds are defined, describes the risk indicator category which determines the overall indicator subgroup to which a variable contributes, and notes which indicators do not contribute to the overall risk indicators. By default, all variables contribute to each overall risk indicator equally. Details on how to modify risk thresholds and values for the Weight for Overall Indicator are presented in Section 3.2.

# Table 2.5 Default Risk Thresholds

| Variable | Category | Green | Yellow | Red |
| :--- | :--- | :--- | :--- | :--- |
| Percent Screen Fail of Total Subjects | Enrollment | ≤5% or more less than median value of all sites | >5% and ≤15% more or less than median value of all sites | >15% more or less than median value of all sites |
| Missing Informed Consent | Enrollment | No instances of a missing informed consent | - | At least one instance of a missing informed consent |
| Randomized per Week Active | Enrollment | ≤5% more than median value of all sites | >5% and ≤15% more than median value of all sites | >15% more than median value of all sites |
| Observed Minus Expected Randomized* | Enrollment | <5 below the median of expected enrollment | ≥5 and <10 below the median of expected enrollment | ≥10 below the median of expected enrollment |
| Observed Minus Target Randomized* | Enrollment | <5 below the median of expected enrollment | ≥5 and <10 below the median of expected enrollment | ≥10 below the median of expected enrollment |