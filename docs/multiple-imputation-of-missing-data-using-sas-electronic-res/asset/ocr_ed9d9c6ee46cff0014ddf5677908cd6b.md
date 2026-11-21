# Incomplete Data

# 1a. Imputation Model

Data : \( Y = (Y_{mis}, Y_{obs}) \)
= \( (Y_{1obs}, Y_{1mis}, Y_{2obs}, Y_{2mis}, Y_{3obs}, Y_{3mis}) \)

Distribution : \( f(y \mid \theta) \)

# 1b. Impute the Missing Values

\( f(\hat{Y}_{mis} \mid Y_{obs}, \theta) \)

# 1c. Produce Multiple Imputations

\( \hat{Y}_{(1)} = (\hat{Y}_{mis(1)}, Y_{obs}) \quad \hat{Y}_{(m)} = (\hat{Y}_{mis(m)}, Y_{obs}) \quad \hat{Y}_{(M)} = (\hat{Y}_{mis(M)}, Y_{obs}) \)

# Step 2. Analyze the M Imputed Data Sets

e.g., \( f(Y_1 \mid Y_2, \theta^*) \)

# Step 3: MI Estimation and Inference.

Combining Step 2 analyses.

Step 1 defines the variables and distributional assumptions of the imputation model and applies specific MI algorithms to generate the multiple imputations of the missing values and output a completed data set for each of m=1,...,M repetitions of the imputation process. The definition of the variables and distributional assumptions of the imputation model are primarily the responsibility of you, the user. The guidance and examples provided in this and later chapters are designed to help you make informed decisions on how to select the imputation model for your missing data problem.