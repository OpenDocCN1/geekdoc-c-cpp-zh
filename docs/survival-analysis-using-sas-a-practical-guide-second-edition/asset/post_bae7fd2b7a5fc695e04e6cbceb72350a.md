
heterogeneity is explicitly represented by a random disturbance term, for example,

```
$y = \beta x + \varepsilon$
```

where $\varepsilon$ represents all unmeasured sources of variation in $y$. But in a Cox regression model, for example, there is no disturbance term:

```
$\log h(t) = \alpha(t) + \beta x$.
```

The absence of a random disturbance term does not mean that the model is deterministic. There is plenty of room for randomness in the relationship between the unobserved hazard $h(t)$ and the observed event time. Nevertheless, the presence of unobserved heterogeneity can lead to incorrect conclusions about the dependence of the hazard function on time, and it can also produce biased estimates of the covariate coefficients.

The most serious problem is this: unobserved heterogeneity tends to produce estimated hazard functions that decline with time, *even when the true hazard is not declining for any individual in the sample* (Proschan, 1963; Heckman and Singer, 1985). This fact is most easily explained by an example. Suppose we have a sample of 100 people, all of whom have hazards that are constant over time. The sample is equally divided between two kinds of people: those with a high hazard of death ($h(t)=2.0$) and those with a low hazard of death ($h(t)=0.5$). Unfortunately, we don't know which people have which hazard, so we must estimate a hazard function for the entire sample. Figure 8.1 shows what happens. The empirical hazard function starts out, as you might expect, midway between .5 and 2. But then it steadily declines until it approaches .5 as an asymptote. What's happening is that the high hazard people are dying more rapidly at all points in time. As a result, as time goes by, the remaining sample (the risk set) is increasingly made up of people with low hazards. Because we can estimate the hazard function at time $t$ with only those who are still at risk at time $t$, the estimated hazard will be more and more like the lower hazard.

Figure 8.1 Empirical Hazard Function Produced by Mixing Two Constant Hazards

![](img/8a13a9492d23e0b10e2b3941379c32d0_267_0.png)

Of course, any real life situation will have more than two kinds of people, but the basic principle is the same. Those with higher hazards will tend to die (or experience whatever event is being studied) before those with lower hazards, leaving a risk set that is increasingly made up of low hazard people.

This problem has led to some potentially serious errors in interpreting research results. In the management literature, for example, there has been great interest in the hypothesis of the liability of newness (Hannan and Freeman, 1984). This hypothesis says that when firms are just starting out, they are prone to failure because they lack capital, contacts, traditions, and so on. As firms get older and accumulate resources, they become more resistant to failure. Empirical studies invariably show that, in fact, younger firms do have higher rates of failure than older firms. But this fact does not necessarily prove the hypothesis. The results are equally consistent with the hypothesis that firms differ in their initial vulnerability to failure. Weaker firms go out of business quickly while stronger firms survive.

What can be done? As we'll see in the next section, when events are repeatable, it is quite feasible to separate the true hazard function from unobserved heterogeneity. But when events are not repeatable, as with both human and organizational death, the options are limited. If you find an empirical hazard function that is increasing, then you can validly conclude that the true hazard is increasing for at least some fraction of the sample over some interval of time. But decreasing hazard functions are inherently ambiguous.

There have been numerous attempts to separate the hazard function from unobserved heterogeneity by formulating models that incorporate both. For example, we can insert a random disturbance term into a Weibull hazard model:

```
log h(t) = α log t + βx + ε.
```

But models like this are highly sensitive to the choice of a distribution for ε or the form of the dependence on time. If such models are identified at all, it is only because of the imposition of a particular functional form. That situation is not conducive to drawing reliable conclusions.

What about estimates of the β coefficients? Are they affected by unobserved heterogeneity? Given what we know about linear models, it's a foregone conclusion that coefficients may be severely biased if the unobserved components are correlated with the measured covariates. The more interesting question is what happens when the unobserved disturbance is independent of the measured covariates. Early literature on this question seemed to suggest that coefficient estimates could be grossly biased in unexpected ways. But the work by Gail and colleagues (1984) is more persuasive. They showed that unobserved heterogeneity tends to attenuate the estimated coefficients toward 0. On the other hand, standard errors and test statistics are not biased. Therefore, a test of the hypothesis that a coefficient is 0 remains valid, even in the presence of unobserved heterogeneity. It's also important to realize that the attenuation of coefficients is not a problem unique to hazard models, but it occurs with a wide variety of nonlinear models, including logistic regression (Allison, 1987).

## REPEATED EVENTS

All the models and analyses in the preceding chapters presume that no individual experiences more than one event. That's a reasonable presumption if the event is death. But most events in the social sciences are repeatable: births, marriages, job changes, promotions, arrests, residence changes, and so on. There are also many repeatable events that are of interest to biomedical scientists: tumor recurrences, seizures, urinary infections, and hospitalizations, to name only a few. Because so much of survival analysis has focused on deaths, good methods for handling repeated events were relatively slow in coming. Nevertheless, several important developments have occurred in recent years, and some of those methods are now available in SAS. Before examining the newer methods, however, we need to consider what's wrong with conventional methods.

### Problems with Conventional Methods

There are basically two approaches to analyzing repeated events with standard software. First, you can do a separate analysis for each successive event. Suppose, for example, that you have reproductive histories for a sample of women who are married or who have ever been married, and you want to estimate a model for birth intervals. You start with an analysis for the interval between marriage and the first birth. For all those women who had a first birth, you then do a second analysis for the interval between first birth and second birth. You continue in this fashion until the number of women gets too small to reliably estimate a model.

For a more detailed example, let's look at some simulated data on job changes. For 100 people, I generated repeated job durations, from the point of entry into the labor market until 20 years had elapsed, at which time observation was terminated. Thus, people whose first job lasted more than 20 years were censored at year 20. Everyone else had exactly one censored job (the one still in progress in year 20) and at least one uncensored job. A total of 395 jobs were produced.

Each person was assigned a certain number of years of schooling (ED) that did not vary over jobs. Each job had a prestige score (ranging from 1 to 100), as well as a salary (in thousands of dollars) that remained constant during the job. The duration for each job was generated by a Weibull model that included ED, PRESTIGE, and the logarithm of SALARY as covariates. Coefficients were invariant across people and across time.

Output 8.1 displays the first 20 cases out of the 395 jobs in the working data set. ID is a variable that distinguishes different people. We see that these 20 jobs were held by four people: 6 jobs for person 1, 1 job for person 2, 3 for person 3, and 10 for person 4. EVENT is the censoring indicator. The variable SEQ simply keeps track of where each job is in a person's sequence of jobs. LOGSAL is the natural logarithm of salary.
