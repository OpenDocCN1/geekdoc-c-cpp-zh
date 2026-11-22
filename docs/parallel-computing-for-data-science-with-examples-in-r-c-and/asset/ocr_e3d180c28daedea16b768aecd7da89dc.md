# Chapter 13

# Inherently Statistical Approaches: Subset Methods

A recurrent theme in this book has been that it is easy to speed up embarrassingly parallel (EP) applications, but the rest can be quite a challenge. Fortunately, there exist methods for converting many non-EP statistical problems to EP ones that are equivalent or reasonable substitutes.

I call this software alchemy. Such methods will be presented in this chapter, with the main focus being on one method in particular, Chunk Averaging (CA). Brief overviews will also be given of two other methods.

Let's set some notation. It will be helpful to have at hand the concept of a “typical rectangular data matrix,” with n rows, i.e., n observations, and p columns, that is, p variables. Also, suppose we are estimating a population parameter $\theta$, possibly vector-valued. Our estimator for the full data set is denoted by $\hat{\theta}$, which we will often call the “full estimator.”

# 13.1 Chunk Averaging

CA has been treated in specialized form by various authors since 1999. The general form presented here is adapted from my own research, Software Alchemy: Turning Complex Statistical Computations into Embarrassingly-