
```
alph=exp(-m*g);
_dist=upcase(_dist);
if _dist='LOGNORMAL' or _dist='LNORMAL' then do;
   do t=min to max by inc;
   z=(log(t)-m)/s;
   f=exp(-z*z/2)/(t*s*sqrt(2*3.14159));
   Surv=1-probnorm(z);
   h=f/Surv;
   output;
   end;
end;
else if _dist='GAMMA' then do;
   k=1/(d*d);
   do t=min to max by inc;
   u=(t*exp(-m))**(1/s);
   f=abs(d)*(k**u*d)**k*exp(-k*u**d)/(s*gamma(k)*t);
   Surv=1-probgam(k*u**d,k);
   if d lt 0 then Surv=1-Surv;
   h=f/Surv;
   output;
   end;
end;
else if _dist='WEIBULL' or _dist='EXPONENTIAL' or _dist='EXPONENT' then do;
   do t=min to max by inc;
   h=g*alph**t**(g-1);
   output;
   end;
end;
else if _dist='LLOGISTIC' or _dist='LLOGISTIC' then do;
   do t=min to max by inc;
   h=g*alph**t**(g-1)/(1+alph**t**g);
   output;
   end;
end;
else put 'ERROR:DISTRIBUTION NOT FITTED BY LIFEREG';
run;
proc gplot;
plot h*t / haxis=axis2 vaxis=axis1 vzero;
symbol1 i=join v=none c=black;
axis1 label=(f=titial angle=90 'Hazard');
axis2 label=(f=titial justify=c 'time' f=titial justify=c "&model");
run; quit;
%mend lifehaz;
```

## THE PREDICT MACRO

The PREDICT macro produces predicted survival probabilities for all individuals in a sample for specified survival times, based on models fitted by PROC LIFEREG. You must specify OUTTEST=name1 in the PROC LIFEREG statement. You must also specify the OUTPUT statement with OUT=name2 and XBETA=name3. The probabilities are written to the output window and also to a temporary SAS data set named _PRED_.

To use the macro, you must first read it into your SAS session. This can be done by simply copying the text of the macro into the editor window and then running it. Alternatively, you can use the %INCLUDE statement to specify the name and location of the file containing the macro (which must have a .sas extension). Once the macro has been read into SAS, you can use it repeatedly during your SAS session. For an example using the PREDICT macro, see the section Generating Predictions and Hazard Functions in Chapter 4.

### Parameters

- **OUTEST=**: specifies the name of the data set produced by the OUTTEST= option in PROC LIFEREG.
- **OUT=_LAST_**: specifies the name of the data set produced by the OUT= option in PROC LIFEREG.
- **XBETA=**: specifies the name used with the XBETA= option in the OUTPUT statement.
- **TIME=**: specifies the survival time to be evaluated. This time must be in the same metric as the event times.

### Program

```sas
%macro predict (outest=, out=_last_,xbeta=,time=);
/**********************************************************************/
Example: To get 5-year survival probabilities for every individual
in the sample (assuming that actual survival times are measured in
years);
%predict(outest=a, out=b, xbeta=lp, time=5).
**********************************************************************/
data _pred_;
_p_=1;
set &outest point=_p;
set &out;
lp=&xbeta;
t=&time;
gamma=1/_scale_;
alpha=exp(-lp*gamma);
prob=0;
_dist_=upcase(_dist_);
if _dist_='WEIBULL' or _dist_='EXPONENTIAL' or _dist_='EXPONENT' then prob=exp(-alpha*t**gamma);
if _dist_='LOGNORMAL' or _dist_='LNORMAL' then prob=1-probnorm((log(t)-lp)/_scale_);
if _dist_='LLOGISTIC' or _dist_='LLOGISTIC' then prob=1/(1+alpha*t**gamma);
if _dist_='GAMMA' then do;
  d=shape1;
  k=1/(d*d);
  u=(t*exp(-lp))**gamma;
  prob=1-probgam(k*u**d,k);
  if d lt 0 then prob=1-prob;
end;
drop lp gamma alpha _dist_ _scale_ intercept _shape1_ model_name type status prob _inlike_ d k u;
run;
proc print data=_pred_;
run;
%mend predict;
```

## APPENDIX 2 Data Sets

| Item | Page |
|------|------|
| Introduction | 299 |
| The MYEL Data Set: Myelomatosis Patients | 299 |
| The RECID Data Set: Arrest Times for Released Prisoners | 300 |
| The STAN Data Set: Stanford Heart Transplant Patients | 301 |
| The BREAST Data Set: Survival Data for Breast Cancer Patients | 302 |
| The JOBDUR Data Set: Durations of Jobs | 302 |
| The ALCO Data Set: Survival of Cirrhosis Patients | 302 |
| The LEADERS Data Set: Time in Power for Leaders of Countries | 303 |
| The RANK Data Set: Promotions in Rank for Biochemists | 304 |
| The JOBMULT Data Set: Repeated Job Changes | 305 |

## INTRODUCTION

This appendix provides information about the data sets used as examples in this book. They are listed in the order in which they are discussed in the main text. All data are written in free format, with the variables appearing in the order given in each of the following sections. These data sets are available on the Web at support.sas.com/publishing/authors/allison.html.

## THE MYEL DATA SET: MYELOMATOSIS PATIENTS

The MYEL data set contains survival times for 25 patients diagnosed with myelomatosis (Peto et al., 1977). The patients were randomly assigned to two drug treatments. The entire data set is listed in Output 2.1. These data are used extensively in Chapter 3 to illustrate the LIFETEST procedure and briefly in Chapter 5. The variables are as follows:

- DUR is the time in days from the point of randomization to either death or censoring (which could occur either by loss to follow up or termination of the observation).
- STATUS has a value of 1 if dead and a value of 0 if censored.
- TREAT specifies a value of 1 or 2 to correspond to the two treatments.
- RENAL has a value of 1 if renal functioning was normal at the time of randomization; it has a value of 0 for impaired functioning.

## THE RECID DATA SET: ARREST TIMES FOR RELEASED PRISONERS

The RECID data set contains information about 432 inmates who were released from Maryland state prisons in the early 1970s. This data set is used in Chapters 3, 4, and 5. The first 20 cases are listed in Output 3.10. The data were kindly provided to me by Dr. Kenneth Lenihan who was one of the principal investigators. The aim of this research was to determine the efficacy of financial aid to released inmates as a means of reducing recidivism. Results from the study are described in Rossi, Berk, and Lenihan (1980). (This book also reports results from a much larger follow-up study done in Texas and Georgia.) Half the inmates were randomly assigned to receive financial aid (approximately the same amount as unemployment compensation). They were followed for 1 year after their release and were interviewed monthly during that period. Data on arrests were taken from police and court records. The data set used here contains the following variables:

- **WEEK**: is the week of first arrest; WEEK has a value of 52 if not arrested.
- **ARREST**: has a value of 1 if arrested; otherwise, ARREST has a value of 0.
- **FIN**: has a value of 1 if the inmate received financial aid after release; otherwise, FIN has a value of 0. FIN is randomly assigned, with equal numbers in each category.
- **AGE**: is the age in years at the time of release.
- **RACE**: has a value of 1 if the inmate is black; otherwise, RACE has a value of 0.
- **WEXP**: has a value of 1 if the inmate had full-time work experience before incarceration; otherwise, WEXP has a value of 0.
- **MAR**: has a value of 1 if the inmate was married at the time of release; otherwise, MAR has a value of 0.
- **PARO**: has a value of 1 if released on parole; otherwise, PARO has a value of 0.
- **PRIO**: is the number of convictions before the current incarceration.
- EDUC is the highest level of completed schooling, coded as
  - 2 = 6th grade or less
  - 3 = 7th to 9th grade
  - 4 = 10th to 11th grade
  - 5 = 12th grade
  - 6 = some college
- EMP1-EMP52 represents the employment status in each of the first 52 weeks after release. These variables have values of 1 if the inmate was employed full time; otherwise, EMP1-EMP52 have values of 0. Data are missing for weeks after the first arrest.

## THE STAN DATA SET: STANFORD HEART TRANSPLANT PATIENTS

Various versions of data from the Stanford Heart Transplant study have been reported in a number of publications. The data set used in Chapter 5, “Estimating Cox Regression Models with PROC PHREG,” appeared in Crowley and Hu (1977). The sample consisted of 103 cardiac patients who were enrolled in the transplantation program between 1967 and 1974. After enrollment, patients waited varying lengths of time until a suitable donor heart was found. Patients were followed until death or until the termination date of April 1, 1974. Of the 69 transplant recipients, only 24 were still alive at termination. At the time of transplantation, all but four of the patients were tissue typed to determine the degree of similarity with the donor. The data set contains the following variables:

- DOB is the date of birth.
- DOA is the date of acceptance into the program.
- DOT is the date of transplant.
- DLS is the date last seen (death date or censoring date).
- DEAD has a value of 1 if the patient is dead at DLS; otherwise, DEAD has a value of 0.
- SURG has a value of 1 if the patient had open-heart surgery before DOA; otherwise, SURG has a value of 0.
- M1 is the number of donor alleles with no match in the recipient (1 through 4).
- M2 has a value of 1 if the donor and recipient mismatch on the HLA-A2 antigen; otherwise, M2 has a value of 0.
- M3 is the mismatch score.

All date variables are in the mm/dd/yy format.
