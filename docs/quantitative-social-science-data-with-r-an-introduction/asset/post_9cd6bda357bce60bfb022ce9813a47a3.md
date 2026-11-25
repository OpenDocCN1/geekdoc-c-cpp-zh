
## Chapter Contents

- What Makes a Good Hypothesis?
- Crafting Good Hypotheses
- Developing Hypotheses from Data Visualisations
- Conclusion
- Additional Resources

## DEVELOPING HYPOTHESES

Quantitative social science seeks to explain phenomena and determine relationships in an empirically rigorous manner. Critical to this endeavour is developing clear empirical hypotheses that a researcher can test using data and statistical methods. We could spend considerable time navel-gazing about the philosophy of empirical research, indulging in extraneous existential discussions, but instead, in this chapter, we discuss and work on creating “good” empirical hypotheses from a practical standpoint. We will first define what makes a good hypothesis and then go through a host of examples. In the last section of the chapter, we will get an initial look at how visualising relationships helps our hypothesis building. This is one of the few chapters in the book where R is not integrated into the discussion.

By the end of this chapter, you should be able to:

- Understand what makes a good empirical and quantitative hypothesis
- Understand how to make hypotheses empirically clear
- Write your own good hypotheses
- Examine data to help develop hypotheses

### WHAT MAKES A GOOD HYPOTHESIS?

There is not one answer to what makes a good hypothesis. At the end of the day, a good empirical hypothesis provides a clear expectation of a relationship that one can actually quantitatively test. You would be surprised how often people develop ‘hypotheses’ that they cannot test given their data. Sometimes this is due to a simple misunderstanding, such as incorrectly identifying the unit of analysis (e.g. developing a hypothesis for individuals but the data is actually only about cities). Other times, researchers may develop hypotheses that require logical leaps from their data and methods to adequately test.

In this chapter, given a dataset and variables, our main focus is on how we develop good hypotheses (or at least not bad hypotheses) that have a clear empirical test. In particular, our hypothesis needs to be an explicit statement of how a predictor variable is expected to affect an outcome variable. A hypothesis puts your empirical theory into action through a testable empirical and quantitative form.

While there is not one way to write a good hypothesis, there are two main components that good hypotheses should have. First, a good hypothesis should provide an expected direction of the relationship between the predictor and outcome variables. Direction means including whether something is increasing or decreasing, more or less, greater or smaller, higher or lower, etc. In essence, what is the expected effect that the predictor variable will have on the outcome variable? Notice the term expected. When we develop hypotheses, we are creating something that is testable, and thus falsifiable, and therefore it is something we expect, but do not know for certain until we actually test it.

Second, a hypothesis should provide some type of comparison. At the most basic level, we can do this by breaking our predictor variable in half and comparing expected relationships of the high and low values on the outcome variable. We do this by including terms like compared to or than. There are other times when we do not need an explicit comparison, because we are describing the expected relationship in a more continuous manner, such as increasing or decreasing.

If these two recommendations are not clear, they should be by the end of this chapter. We will look at examples ad nauseam, because developing a good hypothesis is an essential element of QSS. Understanding the expected relationship between predictor and outcome variables allows us to quickly take statistical analysis results and convert them into 'plain language'. Again, being able to explain statistical results in plain language is one of the key aspects that separates QSS from applied statistics.

There are three final things to note about developing hypotheses. First, a good hypothesis is structured as the effect of the predictor variable on the outcome variable (i.e. x->y). The predictor variable always comes first in a hypothesis, followed by the expected effect on the outcome variable. Second, we need to have a different hypothesis for each predictor variable; we cannot just clump a bunch of them together. So, if we have three predictors, we need to develop three different hypotheses. This may become clearer when we move to hypothesis testing and more advanced statistical analysis. Third, a well-written and well-formed hypothesis does not have to fit intuition. While some hypotheses make more sense to us a priori, we can create good hypotheses that may intuitively sound ridiculous. That is, these are hypotheses that are correct in form, but may strike us as likely to be wrong. But the point of QSS is to take any hypothesis and be able to tell whether there is any statistical merit to it. There are times when you may hear a hypothesis and think it sounds completely wrong, only to discover that it has statistical merit. A now classic example comes from Freakonomics by Steven Levitt and Stephen Dubner (2006), which, if you have not read it, is a reader-friendly version of quirky empirical and quantitative economics articles by Levitt and co-authors. One chapter in the book presents this hypothesis: higher abortion rates are expected to lead to lower crime rates. What the analysis showed was that US states that legalised abortion saw drops in crime before states that only legalised abortion after the US Supreme Court case Roe v. Wade. A priori this is a hypothesis that may sound completely wrong, but turns out to have statistical merit.

Now that we have reviewed critical elements of good hypotheses and related concerns, let's move on to actually developing good hypotheses through a host of examples.

### CRAFTING GOOD HYPOTHESES

### Example 1: Old People Vote?

Let's think about the relationship between age and voter turnout. Suppose you encounter the following hypothesis:

> Age is related to whether someone turns out to vote.

We might think 'OK, that is probably correct'. But what is the problem with this current hypothesis, based on the discussion in the previous section? There is nothing here that tells us the direction or provides a comparison of the relationship between age and voter turnout. All it says is that there is some relationship between age and voting. As a testable empirical hypothesis it is rather terrible. How do we make it better? Let's use informed intuition:

> Old people are more likely to vote than young people.

How about this hypothesis? Well, we have direction (‘more likely’) and comparison (‘old people ... than ... young people’). This ticks our two main components, and further it is something that is likely to be easy to test. So, yes, this is a much better hypothesis. Additionally, what is the predictor variable and what is the outcome variable? The predictor variable is age and the outcome variable is vote, since we are talking about the effect of age on voting; also, age comes first in the hypothesis. A final thing to ask is what is the unit of analysis? The unit of analysis is individuals/people/voters, since we are making a statement on the individual level. We could also write the hypothesis in a slightly different manner:

*As age increases, people are more likely to vote.*

Here, we do not include a specific comparison along the lines of compared to or than, but instead it is clear that the intended hypothesis is that older people vote more than young people. It is perfectly fine to write hypotheses in this manner. However, for students just beginning to learn about developing good hypotheses, I often advise writing the more explicit compared to or than version of the hypothesis. It is also the case that if we have a nominal or ordinal predictor variable it may not make too much sense to discuss ‘increasing/decreasing’ on the variable.

What if we had the following hypothesis?

*Old people are less likely to vote than young people.*

While it might be counter-intuitive, in terms of structure this is a good hypothesis. Even if a hypothesis seems intuitively wrong, it can still take on the correct form. We perform statistical analysis to decide whether or not the hypothesis has merit. Therefore, having non-intuitive hypotheses is fine, given that we are engaging in data analysis.

### Example II: Rich People Don't Care about Poor People?

Consider this hypothesis:

*An individual's income is related to their view on welfare programmes.*

This is a bad empirical hypothesis, because it does not provide any expectations of the relationship between income and views on welfare. All it says is that they are related. We might think this hypothesis is fine because intuitively most people believe that rich individuals are generally less supportive of welfare programmes than poor individuals. However, we need to be explicit as to what we are going to empirically test.

There are many ways to make this hypothesis better and provide a clearer link to an empirical test. We might rewrite it as:

*Rich individuals are expected to be less supportive of welfare programmes than poor individuals.*

Or you can flip it around to say:

*Poor individuals are expected to be more supportive of welfare programmes than rich individuals.*
