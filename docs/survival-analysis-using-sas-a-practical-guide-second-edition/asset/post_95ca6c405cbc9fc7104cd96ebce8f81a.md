
- has a facility for nonparametric adjustment of nuisance variables (stratification).

PROC PHREG can also do log-rank tests (using a single dichotomous covariate). PROC PHREG will even do Kaplan-Meier estimation (by fitting a model with no covariates and using the BASELINE statement to produce a table of survival probabilities).

Beyond these intrinsic advantages, Cox regression has the considerable attraction of being widely used, accepted, and understood. What's the point of choosing a marginally superior method if your audience is confused or skeptical and you have to waste valuable time and space with explanation and justification? For better or worse (mostly for better), Cox regression has become the standard, and it makes little sense to choose a different method unless you have a good reason for doing so. Having said that, I'll now suggest some possible good reasons. They are presented in the form of questions that you should ask yourself when deciding on a method.

## Is the Sample Large with Heavily Tied Event Times?

As we saw in Chapter 5, PROC PHREG can deal with situations in which there are many events occurring at the same recorded times using either the DISCRETE method or the EXACT method. Unfortunately, those options can take a great deal of computer time that increases rapidly with sample size. If you have a sample of 10,000 observations with only 10 distinct event times, you can expect to wait a long time before you see any output. Why wait when the alternatives are so attractive? The complementary log-log and logit methods of Chapter 7 estimate exactly the same models as the EXACT and DISCRETE methods with statistical efficiency that is at least as good as that provided by PROC PHREG.

## Do You Want to Study the Shape of the Hazard Function?

In some studies, one of the major aims is to investigate hypotheses about the dependence of the hazard on time. Cox regression is far from ideal in such situations because it treats the dependence on time as a nuisance function that cancels out of the estimating equations. You can still produce graphs of the baseline survival and hazard functions, but those graphs don't provide direct tests of hypotheses.

With PROC LIFEREG, on the other hand, you can produce formal hypothesis tests that answer the following sorts of questions:

- Is the hazard constant over time?
- If not constant, is the hazard increasing, decreasing, or non-monotonic?
- If increasing (or decreasing), is the rate of change going up or down?

All of these questions are addressed within the context of smooth parametric functions. If that seems too restrictive, you can get much more flexibility with the piecewise exponential, or with maximum likelihood estimation of the logit or complementary log-log models. With these models, the time scale is chopped into intervals, and the least restrictive models have a set of indicator variables to represent those intervals. Restrictions can easily be imposed to represent functions of almost any desired shape. A further advantage of these multiple-record methods is that two or more time axes can be readily introduced into a single model. A model for promotions, for example, could include the time since the last promotion, the time since initial employment by the firm, the time in the labor force, and the time since completion of education.

So if you want to study the dependence of the hazard on time, there are good alternatives to Cox regression. But whatever method you use, I urge you to be cautious in interpreting the results. As we saw in Chapter 8, “Heterogeneity, Repeated Events, and Other Topics,” the hazard function is strongly confounded with uncontrolled heterogeneity, which makes hazards look like they are declining with time even when they are constant or increasing. As a result, any declines in the hazard function may be purely artifactual, a possibility that you can never completely rule out.

## Do You Want to Generate Predicted Event Times or Survival Probabilities?

As we saw in Chapter 5, you can use output from the BASELINE statement in PROC PHREG to get predicted median survival times or survival probabilities for any specified set of covariates. Because the BASELINE statement produces a complete set of survivor function estimates, however, getting predicted values or 5-year survival probabilities for a large number of observations can be rather cumbersome. Furthermore, predicted median survival times may be unavailable for many or all of the observations if a substantial fraction of the sample is censored. With PROC LIFEREG, on the other hand, you can easily generate predicted median survival times (or any other percentile) for all observations using the OUTPUT statement. Using my PREDICT macro, you can also produce estimated survival probabilities for a specified survival time.

## Do You Have Left-Censored Data?

The only SAS procedure that allows for left censoring is PROC LIFEREG. In principle, it's possible to adapt Cox regression to handle left censoring, but I know of no commercial program that does this.

## CONCLUSION

While it's good to consider these questions carefully, you shouldn't become obsessed with making the right choice. For most applications, a reasonable case can be made for two or more of these methods. Furthermore, the methods are so similar in their underlying philosophy that they usually give similar results. When they differ, it's typically in situations where the evidence is not strong for any conclusion. If you have the time, it's always worthwhile trying out two or more methods on the same data. If they lead you to the same conclusions, then your confidence is increased. If they are discrepant, your confidence is appropriately reduced. If they are widely discrepant, you should carefully investigate the reasons for the discrepancy. Perhaps you made an error in setting up one method or the other. Maybe there's a serious peculiarity in the data. Search for outliers and examine residuals and influence diagnostics. Discrepancies are often a powerful indication that there is something important to be learned.

## APPENDIX 1
Macro Programs

- Introduction 293
- The LIFEHAZ Macro 293
- The PREDICT Macro 296

### INTRODUCTION

In the main text, I introduced two macros for carrying out certain auxiliary analyses with PROC LIFEREG. They are listed here with instructions and background information. They are also available on the Web at www.pauldallison.com.

Both of the macro programs use keywords for the required and optional parameters. Default values (if any) are given after the equal sign in the parameter list. Thus, you only need to specify parameters that differ from the default value, and you can specify these parameters in any order in the macro call.

### THE LIFEHAZ MACRO

The LIFEHAZ macro produces parametric plots of hazard functions based on models fitted by PROC LIFEREG. In the LIFEREG procedure, you must specify OUTEST=name1 in the PROC LIFEREG statement. You must also use the OUTPUT statement with OUT=name2 and XBETA=name3. By default, the hazard is plotted for the mean value of the XBETA option (the linear predictor). If you want a plot for a specific observation, you must specify the observation number (OBSNO) when you invoke the macro. The macro requires SAS/GRAPH software.

To use the macro, you must first read it into your SAS session. This can be done by simply copying the text of the macro into the editor window and then running it. Alternatively, you can use the %INCLUDE statement to specify the name and location of the file containing the macro (which must have a .sas extension). Once the macro has been read in to SAS, you can use it repeatedly during your SAS session. For an example using the LIFEHAZ macro, see the section **Generating Predictions and Hazard Functions in Chapter 4, “Estimating Parametric Regression Models with PROC LIFEREG.”**

### Parameters

- OUTEST= specifies the name of the data set produced by the OUTEST= option in PROC LIFEREG.
- OUT= specifies the name of the data set produced by the OUT= option in PROC LIFEREG.
- XBETA= specifies the name used with the XBETA= option in the OUTPUT statement.
- OBSNO= specifies the sequence number of the observation for which you want plots of the hazard function. (The default method is to use the mean of the linear predictor to generate the hazards.)

### Program

```
%macro lifehaz(outest=,out=,obsno=0,xbeta=lp);
/**************************************************************/
Version 2.0 (9-14-01)

This version of LIFEHAZ works for SAS Release 6.12 through
Release 9.2.

***************************************************************/
data;
set &outest;
call symput('time',_NAME_);
run;
proc means data=&out noprint;
var time &xbeta;
output out=c_ min(time)=min max(&time)=max mean(&xbeta)=mean;
run;
data;
set &outest;
call symput('model',_dist_);
s_scale;
d=_shape1;
y_=&obsno;
set c_ (keep=min max mean);
if y_=0 then m=mean;
else do;
set &out (keep=&xbeta) point=y_;
m=&xbeta;
end;
inc=(max-min)/300;
g=1/s;
```
