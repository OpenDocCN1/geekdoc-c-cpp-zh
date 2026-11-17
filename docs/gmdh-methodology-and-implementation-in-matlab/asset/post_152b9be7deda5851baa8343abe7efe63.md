
in terms of choosing the best pumping components of the system that are consistent with the physical properties.

- 2. Determining the most relevant and influential input parameters involved in estimating pressure drop can improve the modeling procedure. This can be done through the automated framework to exploit information inherent in modeled data sets in order to estimate the pressure drop by GMDH approach. This helps reduce the curse of dimensionality, which is greatly affecting modelling running time, overfitting, suspected collinearity and numerical instability [16].

- 3. Investigating the potential of using AIM technique in this new area, while no past research had been conducted to model such a feature (generic model).

- 4. Exploring the suitability of the best current empirical correlations and mechanistic models in estimating pressure drop in pipeline systems with a wide range of angle of inclinations and under field conditions.

- 5. GMDH model will serve as an easy and applicable mathematical correlation with the most relevant input parameters to the pressure drop target.

## 1. LITERATURE REVIEW

This part of the research deals with the revision of the most commonly used correlations and mechanistic models and their drawbacks in estimating pipeline pressure drop in multiphase flow. It is worthy to mention that no single study in the literature could be found presenting pressure drop estimation in pipelines under multiphase conditions using Abductive networks and taking into consideration wide range of angles of inclination. In this chapter, only publications from literature that have pronounced major contribution to this study will be reviewed. Special emphasis will be given to Beggs and Brill correlation, because it has been designed originally to be applied for all angles of pipe inclination [3]. Additional prominence will be devoted to some mechanistic models, which show reliable performance in estimating pressure drop by industry.

### 1.1. Introduction

Multiphase flow problem is quite complex since the problem has no analytical solution. Numerous factors are contributing to the nature of this problem such as slippage of the gas past the oil, change of the flow patterns with decreasing pressure to the surface, and mass transfer change between coexisting phases. Two schemes had been proposed in literature to solve this problem, namely empirical correlations and mechanic models.

The first approach had been conceived in 1940s [9]. It was based on experimental observations and limited laboratory data. The main target of this approach had to meet certain individual design considerations. The second (semi-empirical) approach called mechanic modeling had appeared in the early 1980s [6] which had been based on combining the resulting steady state equations and experimental data of multiphase fluids. This approach received wide acceptance from the oil industry since it was adopting the physical phenomenon and conservation of mass and energy principles.

There are many correlations and mechanic models used for estimating pressure drop in pipelines. However, only a few of them are designed to estimate the pressure drop at all angles of inclination. Researchers noticed that most of these correlations were developed under laboratory conditions and are, consequently, inaccurate when scaled-up to oil field conditions [15].

Empirical correlations fail to address the true and complex behavior of multiphase flow since adding more data to the latest empirical models resulted in no improvement in accuracy of pressure drop estimation and design of multiphase systems. Application of empirical correlations to a broad range of data usually results in errors in the range of ± 20% in pressure drop prediction [4].

The mechanic method is a semi-empirical approach that deals with addressing physical phenomena of multiphase flow. The mechanisms of multiphase flow are established using mathematical modeling approach. Each flow pattern and its transition phase are comprehensively studied using fluid dynamics. Such flow patterns are presented in horizontal, deviated, and vertical flow [4]. The technique of mechanic modeling has coupled the laboratory, field measurements and the most important factors affecting the multiphase mechanism. The prediction capability of these models is greatly enhanced when compared to the empirical correlations [13].

## 2. THEORY OF ABDUCTIVE NETWORKS

### 2.1. Overview

This part deals with addressing the concept of AIM. It consists of fundamentals and procedure of GMDH-Based Abductive Networks, types of Abductive networks. Comprehensive mathematical representation however will be presented along with most commonly used algorithm types.

### 2.2. History of GMDH

The GMDH-based abductive networks algorithm was built up by Professor Alexey G. Ivakhnenko in the year 1968 at the Institute of Cybernetics in Kyiv (Ukraine). The major purpose of its introduction was the recognition of relationships in large complex nonlinear multidimensional systems, their approximation, and prediction. To reach its current status, the GMDH-based abductive network algorithm has passed several rejuvenations and modifications by several researchers. However, Japanese and Polish scientists had contributed significantly to the update of the algorithm [14]. They concluded that “GMDH is the best method for solving the AI problems-identification, short-term and long-term forecast of random processes and pattern recognition in complex systems”. Mathematical GMDH theory showed that regression analysis can be described as the particular case of GMDH [7]. Most of the updated GMDH theory has been reported in Ukrainian journal “Automatica”. It is clearly shown that the journal subdivided the progress in GMDH theory into five sub eras. Major contributions will be reported as follows:

- Period 1968-1971: This period is distinguished by application of one regularity criterion for solving of the problems of clustering, pattern detection and short-term forecasting. As reference functions polynomials, logical nets and Bayes probability formulas were used. However, noise-immunity was not investigated in this period.

- Period 1972-1975: This period is featured by solving the problem of modeling of noisy data and with incomplete information basis. Multi-criteria selection and utilization of additional prior information for noise-immunity increasing were proposed.

- Period 1976-1979: This period is marked by the investigation of the convergence of multilayered GMDH algorithms. It was shown that some multilayered algorithms have “multilayerness error”. The solution of objective systems analysis problems by multilayered GMDH algorithms was proposed.

- Period 1980-1988: Many important theoretical results were received. It became evident that full physical models are not suitable to be used for long-term forecasting. It was confirmed, that nonphysical models of GMDH are more accurate for approximation and forecast than physical models of regression analysis.

- Period 1989-to present time: This period is characterized by the development of new algorithms for nonparametric modeling of fuzzy objects and Simplified Learning Programming algorithm for expert systems. The current progress is devoted to development of twice-multilayered neurons and parallel combinatorial algorithms for multiprocessor computers.

### 2.3. Fundamentals and Procedure of GMDH-Based Abductive Networks

The proposed algorithm is based on a multilayer structure using the general form, which is referred to as the Kolmogorov-Gabor polynomial (Volterra functional series)

```
y = a_0 + \sum_{i=1}^m a_i x_i + \sum_{i=1}^m \sum_{j=1}^m a_{ij} x_i x_j
+ \sum_{i=1}^m \sum_{j=1}^m \sum_{k=1}^m a_{ijk} x_i x_j x_k ..., (2.1)
```

where the external input vector is represented by X = (x1, x2, ...), y is the corresponding output value, and a is the vector of weights and coefficients. The polynomial equation represents a full mathematical description. The whole system of equations can be represented using a matrix form as shown below in (2.2).

\( X = \begin{bmatrix} x_{11} & x_{12} & \dots & \dots & x_{1M} \\ x_{21} & x_{22} & \dots & \dots & x_{2M} \\ \vdots & \vdots & \vdots & x_{ij} & x_{iM} \\ \vdots & \vdots & \vdots & \vdots & \vdots \\ x_{N1} & x_{N2} & \dots & \dots & x_{NM} \end{bmatrix}, y = \begin{bmatrix} y_1 \\ y_2 \\ \vdots \\ y_N \end{bmatrix} . \quad (2.2) \)

Equation (2.1) can be replaced by a system of partial polynomial for the sake of simplicity as shown by (2.3)

\( y = a_0 + a_1 x_1 + a_2 x_j + a_3 x_i x_j + a_4 x_i^2 + a_5 x_j^2, \quad (2.3) \)

where \( i, j = 1, 2, ..., M; i \neq j \).

The inductive algorithm follows several systematic steps to finally model the inherent relationship between input parameters and output target [10]. Data sample of \( N \) observations and \( M \) independent variables (as presented by (2.2)) corresponding to the system under study is required; the data will be split into training set \( A \) and checking set \( B(N = N_A + N_B) \).

Firstly, all the independent variables (matrix of \( X \) represented by (2.2)) are taken as pair of two at a time for possible combinations to generate a new regression polynomial similar to the one presented by (2.3) where \( p \) and \( q \) are the columns of the \( X \) matrix.

\( y_i = a_{pq} + b_{pq}x_{ip} + c_{pq}x_{iq} + d_{pq}x_{iq}^2 + e_{pq}x_{ip}^2 + f_{pq}x_{ip}x_{iq}, \\ \begin{cases} p = 1, 2, ..., M, & p \neq q, \\ q = 1, 2, ..., M, & p < q, \\ i = 1, 2, ..., N. \end{cases} \quad (2.4) \)

A set of coefficients of the regression will be computed for all partial functions by a parameter estimation technique using the training data set A and (2.4).
