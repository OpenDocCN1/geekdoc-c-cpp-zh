# CHAPTER 2
Basic Concepts of Survival Analysis

+   - Introduction 9
+   - Censoring 9
+   - Describing Survival Distributions 15
+   - Interpretations of the Hazard Function 18
+   - Some Simple Hazard Models 20
+   - The Origin of Time 23
+   - Data Structure 26

# INTRODUCTION

In this chapter, I discuss several topics that are common to many different methods of survival analysis:

+   - censoring, a nearly universal feature of survival data
+   - common ways of representing the probability distribution of event times, especially the survivor function and the hazard function
+   - choice of origin in the measurement of time, a tricky but important issue that is rarely discussed in the literature on survival analysis
+   - the basic data structure required for most computer programs that perform survival analysis.

# CENSORING

Not all survival data contain censored observations, and censoring may occur in applications other than survival analysis. Nevertheless, because censored survival data are so common and because censoring requires special treatment, it is this topic more than anything else that unifies the many approaches to survival analysis.

Censoring comes in many forms and occurs for many different reasons. The most basic distinction is between left censoring and right censoring. An observation on a variable T is right censored if all you know about T is that it is greater than some value c. In survival analysis, T is