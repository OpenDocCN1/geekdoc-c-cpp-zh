
using a training dataset and the threshold measure is evaluated in comparison with a testing dataset. Finally, it gives the selected output responses depending on the threshold values.

### 4.3 Gradual Increase of Complexity

While we have considered a linear equation to represent three inputs, the complexity is severely increased by gradually increasing the arguments in the polynomials or partial functions. In COMBI, all possible variants of the model are considered. To demonstrate the concept of a gradual increase in complexity, let us consider three variables of a complete quadratic polynomial that has the form:

```
y = a_0 + a_1x_1 + a_2x_2 + a_3x_3 + a_4x_1^2 + a_5x_2^2 + a_6x_3^2 + a_7x_1x_2 + a_8x_1x_3 + a_9x_2x_3
```

In this case, there are 10 terms that include the constant term $a_0(m = 10)$. The scheme for the gradual increase of complexity in the partial functions is given as follows:

- Step 1: All the models with single arguments are determined.

```
y_1 = a_0, y_2 = a_1x_1, y_3 = a_2x_2, ..., y_{10} = a_9x_2x_3
```

There are $C_{10}^1 = \frac{10!}{1!9!} = 10$ partial models.

- Step 2: All the models with two arguments are determined.

```
y_{11} = a_0 + a_1x_1, y_{12} = a_0 + a_2x_2, ..., y_i = a_0 + a_9x_2x_3
y_j = a_1x_1 + a_2x_2, y_k = a_1x_1 + a_3x_3, ..., y_{45} = a_8x_1x_3 + a_9x_2x_3
```

There are $C_{10}^2 = \frac{10!}{2!8!} = \frac{10 \times 9 \times 8!}{2 \times 8!} = 45$ partial models.

The total number of all possible models constructed for $m$-arguments is:

```
M_1 = C_{10}^1 + C_{10}^2 + C_{10}^3 + C_{10}^4 + C_{10}^5 + C_{10}^6 + C_{10}^7 + C_{10}^8 + C_{10}^9 + C_{10}^{10}
= \sum_{s=1}^{m} C_m^s = 2^m - 1
```

Due to combinatorial restrictions, the number of $M_1$ increases with an increase in the number of parameters, m, for example, if m = 10, then $M_1 = 1,023$ and if m = 15, then $M_1 = 32,767$.

The performance of the algorithm in this chapter is as follows:

- 6 inputs, 2nd degree polynomial takes 15 minutes on 26 CPU.
- 7 inputs, 2nd degree polynomial takes 10 hours on 64 CPU.
- 8 inputs, 2nd degree polynomial takes 500 hours on 1000 CPU and limited complexity from 20 to 45.

Computing the intensity of combinatorial algorithms of the GMDH requires using multiprocessor computing environments in order to reduce processing time. The properties of combinatorial GMDH let us use the concept of processing acceleration and expand the capabilities of the personal computer GMDH program with the power of compute clusters. In order to evaluate the speed optimization and effectiveness of the GMDH program, called compute cluster, Koshulko and Koshulko [1] proposed a method of measuring the model processing rate of combinatorial algorithms and a method of a priori processing time estimation.

### 4.4 Implementation

An overview of the program structure in the form of pseudo-code is given in this section; the original code was written by Oleksiy Koshulko and Anatoliy Koshulko [1].

```
Prototypes:
void combi(...);
double** vdp(...);
void gauss(...);
void comb(...);
void des(...);
void combi(...);
int regi(...);
void pap(...);
void des(...);
void nos(...);
double shuffle(...);
void pushfull(...);
double** shuffle(...);
main(...)
{
- read settings from 'rules.txt' file;
- obtain number of parameter, 'n' of combinatorial search;
- dynamic memory allocation for arrays;
- read data from file 'data.txt' file: x[i][j], y[j];
- if (shuff.flag == 1) shuffle input data;
- check of accuracy;
- normalize data between c_min and c_max bound;
- call comb(...);
- save d[...], 100*es[...], pe[...] in file 'in.txt';
- save y[...], yy[...] in file 'out.txt';
- return 0;
}
```

```
void combi( ... )
{
- obtain # of model, 2^n-1; shk = pow();
- allocate memories to vectors: okaylenie, pjpl, ls, oe, d, df, fs, fs1;
- generate the system of linear equations: fs = nos();
- if ( cri > 1) fk1 = nos();
- generate vector d[.]; desel;
/* start combinatorial search */
{
Rel:
- if ( cri == 0) sum up error squared, osh: regularity condition;
- if ( cri == 1) sum up error squared, osh: regularity with tube;
- if ( cri == 2) sum up error squared, osh: regularity ubibased;
- save sum of error squared, osh in os[.]; and position, g in df[];
- if ( cri == 2) M2;
- if bitwise negated binary vector not yet missed, reflect = 1; adjust d[.]; goto Rel;
} //end combinatorial search
M2: ; print intermediate results in file 'point'.
} //end of combi
```

Details of the code are given in the program which is available to readers from the accompanying CD in the files for Chapter 4.

### 4.5 Output Post-Processing

Regarding the coefficients, the format of the models.csv content needs to be explained. First, it is better to import models.csv into Excel using the following steps:

- Step 1: Open a New Excel sheet.
- Step 2: Click on Data (marked (1) in Figure 4.3).
- Step 3: Click From Text (marked (2) in Figure 4.3).
- Step 4: Navigate to where the file model.csv is located.
- Step 5: Select the file model.csv (marked (3) in Figure 4.4).

![](img/2d438f11aab79acde5a004f211ec93df_106_0.png)

Fig. 4.3 Import models.csv into Excel.

![](img/2d438f11aab79acde5a004f211ec93df_107_0.png)

Fig. 4.4 Step to import models.csv into Excel.

![](img/2d438f11aab79acde5a004f211ec93df_107_1.png)

Fig. 4.5 Step 1 in the Text Import Wizard.

- Step 6: Click Import (marked (4) in Figure 4.4).

The text Import Wizard automatically appears on the screen (see Figure 4.5).

- Step 7: Click Next (see Figure 4.5).

- Step 8: Click Next (see Figure 4.6).

Select Tab (normally default).

Select Other.

- Step 9: Click Next (see Figure 4.7).

![](img/2d438f11aab79acde5a004f211ec93df_108_0.png)

Fig. 4.6 Step 2 in the Text Import Wizard.

![](img/2d438f11aab79acde5a004f211ec93df_108_1.png)

Fig. 4.7 Step 3 in the Text Import Wizard.

![](img/2d438f11aab79acde5a004f211ec93df_109_0.png)

Fig. 4.8 The Import Data Property Manager.

![](img/2d438f11aab79acde5a004f211ec93df_109_1.png)

Fig. 4.9 Exported data appears on an Excel sheet.

- Step 10: Click Finish.

The Import Data Property Manager appears; see Figure 4.8.

- Step 11: Click OK to finish.

The exported data appears on an Excel sheet as shown in Figure 4.9.

Adjust the columns to get the following format:

| CompID | Time(s) | Params | Power | Data | Crit. | CldData | TestDat |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | 0 | 3 | 2 | 27 | 1 | 13 | 0 |
| # | Inaccur. | Norm Crit. | Test Mist | 10 - 11 | 0 - 1 | 0 - 1 | 0 0 0 |
| 25173 | 01:02:44 | 0.222222 | ... | -0.1150606015 | ... | -0.115018901 | ... |
| 29548 | 01:02:43.00 | 0.235505 | ... | -0.1450060922 | ... | -0.005636644 | ... |
| 32500 | 00:09:55.06 | 2.299777 | ... | -0.117292961 | ... | 0.01856524 | ... |
| 24310 | 01:13:44 | 2.47594 | ... | -2.0062563801 | ... | 15.01529250 | ... |

| Freedom | Calc. | Shuffle | Force | Pcs | Same.Perf. |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 4 | 0 | 1 | 10 | 11 | 1 |
| 1 0 0 | 2.002227885 | ... | 0.4500000000 | 1.000000000 | 0.21 - ... |
| 0 | 0.001457785 | ... | 0 | 5.101092648 | ... |
| 0 | 0.001947264 | ... | 0 | 5.966060608 | ... |
| -0.596909928 | 0.01010054 0 | ... | 86.14456758 | ... | ... |
| -2.11016368 | 0.005430049 | ... | -45.31350378 | ... | ... |
| -156.829089 | ... | 1 0 1 | 0 11 | ... | ... |
| 140.5831779 | ... | ... | 45.14844461 | ... | ... |

### 4.6 Output Interpretation

In order to interpret the outputs in Figure 4.9 correctly, we note the following:

- The first two rows of the file are settings; these rows are not important.
- Each row thereafter represents each model.
- # — is the model identifier with the number 29548 assigned, which is one solution.
- Norm-Crit — normalized criterion; not important.
- Test-Mist — this should be Exam.Mist. This is an error value of the examination sample. Replace with "..." if there is no examination sample.
- The coefficients are under the marks such as: 0_1^-1.
- 0_1^-1 is a model component (x1 ^ 0) * (x2 ^ 1) * (x3 ^ -1) or simply (x2 ^ 1) * (x3 ^ -1).
- So, the model '21373' has the form: Y = -0.145600922-18.40026685*x2.

### 4.7 Predictive Model

Follow the same procedure to export the forgraph.csv file into Excel, which outputs the predictive models from COMBI. As can be seen from Table 4.1, four different model outputs are found for 26 data points. Figure 4.10 shows the measured and predicted model for the tool wear problem.

Table 4.1 Measured and predicted output.

| Y[26] | #21373 | #29548 | #32500 | #24310 |
|---|---|---|---|---|
| 2.3 | 1.893203 | 2.119353 | 3.207307 | 2.727313 |
| 2.6 | 2.930003 | 2.726525 | 3.381903 | 3.782256 |
| 1.7 | 0.851724 | 0.482265 | 1.099468 | 1.081881 |
| 2.45 | 3.557487 | 2.880798 | 3.137488 | 1.917779 |
| 2.7 | 4.167122 | 4.227662 | 3.649115 | 3.800456 |
| 1.5 | 0.572274 | 2.226008 | 0.961076 | 0.990436 |
| 2.55 | 0.752647 | 2.850931 | 0.911986 | 1.371785 |
| 2.85 | 3.439538 | 3.919884 | 3.935027 | 3.505939 |
| 2.9 | 3.01135 | 2.593184 | 2.021031 | 1.884775 |
| 3.35 | 2.591391 | 3.11177 | 2.812304 | 2.671649 |
| 4.35 | 4.459701 | 4.376889 | 4.407737 | 4.711417 |
| 3.105 | 2.17457 | 1.916969 | 2.10958 | 1.744093 |
| 3.55 | 3.44748 | 3.025118 | 3.122536 | 2.242167 |
