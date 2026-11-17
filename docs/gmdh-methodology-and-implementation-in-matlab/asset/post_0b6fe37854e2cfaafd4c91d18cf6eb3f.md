
![](img/daa8dcd2f00ff4b3696b74df18c75074_108_0.png)

Fig. 2.2. Multilayer network structure with five input arguments and selected nodes, redrawn from [10].

## 3. RESEARCH METHODOLOGY: DEVELOPMENT AND TESTING OF UNIVERSAL PRESSURE DROP MODELS IN PIPELINES USING POLYNOMIAL GROUP METHOD OF DATA HANDLING TECHNIQUE

### 3.1. Overview

The research methodology involves filling the gap exists in the literature by assessing and evaluating the best MPF (multiphase flow) empirical correlations and mechanistic models. The assessment will be dealing with their performance in estimating pressure drop whilst using available statistical and graphical techniques. The performance of the developed models will be compared against the best available correlations used by the industry. The following schematic diagram (Fig. 3.1) illustrates the sequence of research events.

![](img/daa8dcd2f00ff4b3696b74df18c75074_109_0.png)

Fig. 3.1. Methodology chart for models generation.

It is clearly evident that data collection is the first step in generating a successful modeling study. However, data collection means gathering the relevant information pertinent to the course of study. The attributes should be well known to be contributing to the desired output. Irrelevant information can mislead the desired target. In addition to that the collected data must answer a simple question. Are the quality and quantity of collected data able to provide an improvement for the solution of current problem? Without collecting useful data nobody can tell if the generated model will simply succeed in providing an answer for the questions posed. In the problem of estimating pressure drop in pipelines with a wide range of angles of inclination, so many parameters are known to be contributing in the estimation of pressure drop. However, not all these parameters might be significantly contributed to the final output. Interestingly, some of these parameters cannot be available in the collected data due to some technical problems. Although this insufficiency in the data can reduce the information fed to the model, on the other hand, it might not significantly affect the precision of modeling procedure. Additionally, some of these input parameters were removed from the final data selection due to their low ranges.

A total number of 335 data sets had been utilized during the course of this study for modeling purposes (range of collected data had been presented in Appendix A). Relevant input variables were selected based on the most commonly used empirical correlations and mechanistic models used by the industry. Eight attributes were thought to have a strong impact on the pressure drop estimation, which are: oil rate, water rate, gas rate, diameter of the pipe, length of pipe, wellhead pressure, wellhead temperature, and angle of deviation.

### 3.2. Network Performance Comparison

Pressure drop calculation for Beggs and Brill correlation, Gomez et al. model, Xiao et al. model had been conducted using the freeware DPDLSystem (Delta Pressure Drop-Length System). The stand-alone system involves an iterative approach to predict the length of the pipe's increment corresponding to the values of pressure drop. The software allows great flexibility in selecting PVT (Pressure-Volume-Temperature) methods, type of pressure drop correlation (vertical, inclined, and horizontal), operating conditions, and flow-rate type data. Only test data had been chosen for comparison for each selected model against the proposed AIM models. The network performance comparison had been conducted using the most critical statistical and analytical techniques. Trend analysis, group error analysis, and graphical and statistical analysis are among these techniques.

### 3.2.1. Trend analysis

A trend analysis was performed for each generated model to check whether it was physically correct or not. Interchangeably, this analysis is the syntax of sensitivity analysis. However, it serves as a major ingredient in assessing model building and quality assurance. For this purpose, synthetic sets were prepared where in each set only one input parameter was varied between the minimum and maximum values while other parameters were kept constant at their mean (base) values. This means that each input parameter was changed Once-At-a-Time (OAT) to check its effect at the final output. This helped increase the comparability of the results (all “effects” are computed with reference to the same central point in space).

### 3.2.2. Group error analysis

To demonstrate the robustness of the developed model, another statistical analysis was conducted, which was group error analysis. The purpose of this analysis was to quantify the error produced by each input when grouped to a number of classes based on the average absolute relative error as an indicator. The reason for selecting average absolute relative error is that it is a good indicator of the accuracy of all empirical correlations, mechanistic model; as well as for the new developed AIM model. This effective comparison of all investigated correlations and mechanistic models provides a good means of evaluating models performance. Average absolute relative error was utilized in this analysis by grouping input parameter and hence plotting the corresponding values of average absolute relative error for each set.

### 3.2.3. Statistical error analysis

This error analysis had been utilized to check the accuracy of the models. The statistical parameters used in the present work were: average percent relative error, average absolute percent relative error, minimum and maximum absolute percent error, root mean square error, standard deviation of error, and the correlation coefficient. Those statistical parameters are well known for their capabilities to analyze models' performance, and have been utilized by several authors (see Ayoub [2], Osman et al. [11] and El-Sebakhy et al. [5]).

**Crossplots.** In this graphical-based technique, all estimated values had been plotted against the measured values and thus a crossplot was formed. A 45° straight line between the estimated vs. actual data points was drawn on the crossplot, which denoted as a perfect correlation line. The tighter the cluster about the unity slope line, the better the agreement between the actual and the predicted values. This may give a good sign of model coherence.

### 3.3. Building AIM Model

The process of generating AIM model started by selecting the most input parameters used to generate the previous empirical and mechanistic models. Free software was being used for this purpose [8]. This source code was tested with MATLAB version 7.1 (R14SP3). Despite the software allows great flexibility in selecting the model parameters, it also provides ample interference.

### 3.4. Limitations

The results of the proposed AIM model may be limited in its nature due to data attributes range. The obtained results may suffer degradation due to the type of data used in generating the model. However, the accuracy obtained by the AIM model depends on the range of each input variable and the availability of that input parameter (parameters). Although the main purpose was to explore the potential of using GMDH technique, optimum performance can be obtained using this limited data range in attributes and variables.

Care must be taken when obtained results applied for data type and range beyond that used in generating the AIM model.

## 4. RESULTS AND DISCUSSION

### 4.1. Development of AIM Model

AIM (Polynomial Group Method of Data Handling technique) is a smart type of regression, which utilizes three steps to reach the final output (representation, selection, and stopping). The technique is capable of producing high degree polynomial in effective predictor. In addition, the process starts with initially simple regression relationship to derive more accurate representation in the next iteration. Polynomial GMDH technique is offering a sound representation of input regime to output through the application of regularity criterion. Usually this one can be average absolute percentage error. It is implemented to reduce the error between the actual and estimated target in each layer. A threshold level is applied before each layer is added since in addition of a new layer and neurons depends on this threshold level.

As described initially in Sec. 3.3, software was utilized for building the final AIM model. The constructed model consists of two layers. A total number of 28 neurons were tried initially in the first layer before starting the optimization. At the end of optimization process only two hidden neurons were included, which have been labeled z1 and z2. These two hidden neurons have no units rather they statistically responsible for mapping the relationship between input and output layer. The default selection is only one neuron for the second layer, which was the pressure drop target. The generation of hidden layer which contains these hidden units has been obtained after optimizing the model performance. However three input parameters had shown pronounced effect on the final pressure drop estimate, which were: wellhead pressure, length of the pipe, and angle of inclination. The selection of these three inputs had been conducted automatically without any interference from the user. They were selected based on their mapping influence inside the data set on the pressure drop values.

This topology was achieved after a series of optimization processes by monitoring the performance of the network until the best network
