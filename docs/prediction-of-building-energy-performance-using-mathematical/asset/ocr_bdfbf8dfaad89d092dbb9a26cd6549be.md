| Datasets | Model evaluation parameters | GEP14 for HL | GEP11 for CL |
| :--- | :--- | :--- | :--- |
| Training dataset | R | 0.967 | 0.961 |
| | R² | 0.934 | 0.918 |
| | NMBE (%) | 2.1 | 1.19 |
| | MAE (kWh/m²) | 1.904 | 2.144 |
| | MAPE (%) | 0.086 | 0.087 |
| | RMSE (kWh/m²) | 2.811 | 3.09 |
| | R-RMSE (%) | 1.21 | 1.12 |
| | σ | 0.065 | 0.065 |
| | NSE | 0.912 | 0.879 |
| Testing dataset | R | 0.954 | 0.943 |
| | R² | 0.925 | 0.894 |
| | NMBE (%) | 0.1 | 1.19 |
| | MAE (kWh/m²) | 1.903 | 2.132 |
| | MAPE (%) | 8.60 | 0.867 |
| | RMSE (kWh/m²) | 2.811 | 3.09 |
| | R-RMSE (%) | 0.956 | 0.125 |
| | σ | 0.065 | 0.066 |
| | NSE | 0.912 | 0.912 |

all other proposed models of GEP, i.e., 1.904 and 1.903 for H_l and 2.214 and 2.13 for C_l for training and testing datasets, respectively. Additionally, the values of NMBE for both training and testing datasets are better than the other proposed GEP's predictive model for predicting H_l and C_l of residential buildings, depicted in (Table 7).

Furthermore, the performance indices (p and NSE) for the evaluated prediction model's training and testing datasets (Table 6) were higher than the rest. Overall, the GEP114 for H_l and the GEP11 for C_l of buildings were successfully evaluated and developed to predict H_l and C_l of residential buildings in a selected climate region.

# 3.1.1. GEP heating and cooling load mathematical expressions and expression trees

The mathematical expression and their expression trees (ETs) are generated based on the primary purpose of the ML method's application, which is to develop the simple mathematical expression based on GEP for the estimation of H_l and C_l of buildings.

# a. Formulation and ETs of heating load for residential buildings

Predictive heating load (H_l) = A x B + C - D (11)

A = ((log Rc - Aw) + √(Ag - 9.46))² (12)

B = ((Ar x As) / Rc) x ((10.68 - Ar) / (Dg - Aw)) (13)

C = A_c + (e^(5.41 - Ar)) + R_c (14)

D = H_o + ((-9.06 x Ag) / Rc)² - A_v (15)

![](bbox=[0.52, 0.05, 0.95, 0.6])

Fig. 9. Expression tree of GEP predictive model for heating load of buildings.

# b. Formulation and ET of cooling load for residential buildings

Predictive cooling load (C_l) = √A x (B x ln(C)) / D (16)

A = √(Aw / (1.76 - (Ho x Ar))) + √(Ho + 0.68) (17)

B = ((1 / 1.53Rc) x (A_v + R_c)) (18)

C = log(√(30.35Ar + (H_l x A_v))) + log(Ho / 2.92) (19)

D = (Rc / √((Aw - Ho) + 10.4Rc)) + 2.49 (20)