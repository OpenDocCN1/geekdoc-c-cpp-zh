As we shall see, such a situation is particularly likely to occur when the arriving customers tend to be heterogeneous with respect to the value they place on being served. The extreme case is when they belong to a finite number of classes, with customers in the same class all sharing the same value and the values of different classes being distinct. In this case the smoothed step function, \( U'(\lambda) \), pictured in Figure 2.2 is replaced by an actual step function. Since this form for \( U'(\cdot) \) violates our assumption that \( U(\cdot) \) is continuously differentiable, we do not yet have the machinery to deal with this model. We shall therefore pick up this thread again after we have generalized our model to allow for a discontinuous \( U'(\cdot) \) (in the next section) and introduced a behavioral model based on probabilistic joining rules (in Section 2.3), into which context the multiclass model fits more naturally.

# ## 2.2 Generalizations of Basic Model

In this section we examine the effects of relaxing some of the assumptions of the basic model considered in the last section.

# ### 2.2.1 Nondifferentiable Utility Function

Suppose the utility function \( U(\lambda) \) is concave but not differentiable. From the concavity of \( U(\lambda) \) it follows that the derivative \( U'(\lambda) \) exists a.e. on \( [0, \infty) \). Moreover, \( U(\lambda) \) has a right-hand and a left-hand derivative at all points \( \lambda \in [0, \infty) \). We can extend the definition of \( U'(\lambda) \) to all \( \lambda \in [0, \infty) \) by letting \( U'(\lambda) \) denote the right-hand derivative at \( \lambda \). Since \( U(\lambda) \) is concave, \( U'(\lambda) \) is a nonincreasing function of \( \lambda \) which is \( RCLL \) (Right-Continuous with Left Limits). The left-hand derivative of \( U(\lambda) \) is the left-limit of \( U'(\lambda) \), denoted \( U'(\lambda-) \) and we have

```
\( U'(\lambda-) \ge U'(\lambda), \quad \lambda \in [0, \infty) ,\)
```

with equality at all points where \( U(\lambda) \) is differentiable.

Figure 2.5 illustrates the behavior of the function \( U'(\lambda) \) for the extreme case in which \( U(\lambda) \) is piecewise constant (i.e. a step function). As we shall see (cf. Section 2.3.4 below), this case corresponds to the situation when the arriving customers belong to a finite number of classes, with customers in the same class all sharing the same value and the values of different classes being distinct.

Now consider how the definition of the individually optimal arrival rate changes in this generalized setting. Again, our intuition is based upon interpreting \( U'(\lambda) \) as the utility received by the marginal user when the arrival rate is \( \lambda \). Suppose the full price equals \( \pi \). As long as this marginal utility is greater than \( \pi \), there is an incentive to increase \( \lambda \). Thus, in the generalized setting, the individually optimal arrival rate associated with this particular full price \( \pi \) is characterized by the following condition:

```
\( U'(\lambda-) \ge \pi \ge U'(\lambda) . \quad (2.14)\)
```