# # Chapter 6

# GROUP METHOD OF DATA HANDLING USING DISCRETE DIFFERENTIAL EVOLUTION IN MATLAB

Donald Davendra, Godfrey Onwubolu and Ivan Zelinka

# ## ABSTRACT

This chapter describes the application of Group Method of Data Handling (GMDH) using Discrete Differential Evolution (DDE). DDE is a discrete variant of the Differential Evolution algorithm, designed to be used in the integer problem space. This makes it an ideal optimizer for the generic GMDH framework. The code is written in the Matlab software and detailed code description is provided with pseudocode representation given in the chapter for all the major functions.

# ## 1. GROUP METHOD FOR DATA HANDLING

The framework for modeling chosen for this applied research is based on the Group Method for Data Handling (GMDH) introduced by Ivakhnenko (details are found in [2-4]) as a mean of identifying nonlinear relations between input and output variables. The multi-layered iteration (MIA) network is one of the variants of GMDH.