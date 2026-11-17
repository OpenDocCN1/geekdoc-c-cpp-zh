Censoring; otherwise, if Z = max{T, U}, it is termed as Left Censoring. Practically, in the healthcare domain the majority of the survival data is right censored [68].

![](bbox=[0.25, 0.12, 0.75, 0.39])

FIGURE 10.4: An illustration that demonstrates the concept of censoring.

In survival analysis, survival data are normally represented by a tripe of variables (X, Z, δ), where X is the feature vector, and δ is an indicator. δ = 1 if Z is the time to the event of interest and δ = 0 if Z is the censored time; for convenience, Z is usually named the observed time [69]. An example of a small survival dataset, which is from our heart failure readmission problem, is shown in Table 10.2. In this dataset, for simplicity, we show only the patients’ age and sex as our feature set (which is the X in the notation); the “status” is the indicator δ, and the “Gap” is the observed time.

# 10.4.1.2 Survival and Hazard Function

The object of primary interest of survival analysis is the survival function, which is the probability that the time to the event of interest is no earlier than some specified time t [69, 66]. Conventionally, survival function is denoted as S, which is defined as:

$S(t) = Pr(T \ge t).$ (10.29)

It is certain that in the healthcare domain the survival function monotonically decreases with t, and the initial value is 1 when t = 0, which represents the fact that in the beginning of the observation 100% of the observed subjects survive; in other words, none of the events of interest are observed. In contrast, the cumulative death distribution function F(t) is defined as F(t) = 1 − S(t), which represents the probability of time to the event of interest is less than t, and death density function f(t) is defined as f(t) = dF(t)/dt for continuous scenarios, and f(t) = [F(t+Δt) − F(t)]/Δt, where Δt is a short time interval, for discrete scenarios. The relationship among these functions is clearly described in Figure 10.5.

One other function commonly used in survival analysis is the hazard function (λ(t)), which is also known as the force of mortality, the conditional failure rate, or the instantaneous death rate [70]. The hazard function is not the chance or probability of the event of interest, but instead it is the event rate at time t conditional on survival until time t or later. Mathematically, the hazard function