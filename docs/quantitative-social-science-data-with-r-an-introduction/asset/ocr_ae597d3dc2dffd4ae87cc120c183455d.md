This chapter advances and extends the bivariate analysis from the previous chapter by introducing and examining linear regression. Linear regression is considered the “backbone” of quantitative social science and multivariate analysis. Understanding how linear regression works provides a grounding and framework for understanding advanced regression methods.

We start with the bivariate linear regression model as a means to introduce the concept of ordinary least squares (OLS) estimation. Examining the bivariate model provides a clear and simple manner to understand the process of OLS. We also discuss how bivariate regression is subject to issues such as spuriousness and thus we cannot always trust the predicted relationships.

Next we examine multiple regression where we consider several predictor variables at the same time for explaining our outcome variable. This leads to a discussion of how to build a multiple regression model. The final section of this chapter examines the substance of the multiple regression output. This includes model evaluation, statistical significance testing, substantive variable interpretation, and visualisation of regression results.

By the end of this chapter, you should be able to:

+   - Identify when you can use linear regression
+   - Understand the process of OLS
+   - Understand the difference between bivariate and multiple regression
+   - Interpret model fit, statistical significance, and coefficient interpretation
+   - Understand concepts behind model building
+   - Transform predictor variables
+   - Create visualisations of the linear regression relationships

# BASICS

In the previous chapter, we reviewed techniques for statistically analysing bivariate relationships between variables with different levels of measurement. An unanswered question was what we can use when our outcome variable is interval or ratio but our predictors are nominal and/or ordinal (we looked at correlation analysis when we have an outcome and predictor at the interval and/or ratio level). The most common technique is linear regression, where we use the OLS procedure to generate estimates of relationships. The benefit of regression is that for an outcome and predictor variable we get the size of the relationship, the direction of the relationship (positive or negative), and the statistical significance all at the same time. More importantly, regression allows us to easily engage in multivariate analysis, where we add in additional predictor variables. This is called multiple regression and we will explore it later in the chapter. But first, we will explore bivariate regression where we have one outcome variable and one predictor variable.

# Types of Outcome and Predictor Variables

As noted, the main requirement for using linear regression is that our outcome variable is at the interval or ratio level. That is the textbook requirement. In social science, we often do not have the luxury of interval and ratio variables. In some social science fields such as economics such variables