# 10.5.2.2 External Validation Methods

In clinical data analysis, external validation methods are also used to validate whether the learned model can be generalized to other scenarios and other patients [122]. For example, a clinical prediction model is learned from the previous patients, and its performance is validated by the most recently treated patients; this validation method is known as the temporal validation. Geographic validation is another commonly used external validation technique, wherein the training data and testing data are separated not based on the random sampling but on the geographical location from where the data was collected. Once the prediction model has been learned from a local hospital, it will be interesting to see whether it can be viewed as a generalized model and if it will be applicable at other facilities and locations; thus, the geographic validation is needed. In general, if the model performance is similar, the larger the difference between the training and testing dataset, the more general the model is.

# 10.6 Conclusion

In this chapter, we reviewed some of the basic and advanced supervised learning methods that have been used for clinical prediction. Some of the widely used basic statistical methods include: (i) linear regression that is used to estimate a continuous outcome; (ii) logistic regression that is a linear binary classification method; (iii) decision trees that are more suitable for categorical inputs and outputs; and (iv) survival models that are specifically designed for survival analysis. In addition, we also provided a few state-of-the art extensions for some of these basic models. These extensions include: (i) methods for handling sparse data and high-dimensional problems; (ii) kernel tricks to effectively handle nonlinear data distributions; (iii) ensemble approaches to improve the performance of the base models; and (iv) cost-sensitive learning methods to handle imbalanced data. By going through this chapter, we hope that the readers can get a general understanding of different models and pointers to articles that provide more details about effectively using prediction models in clinical medicine. In addition, we also discussed some of the popular evaluation metrics and validation schemes used for estimating the accuracy and utility of the prediction models when applied to healthcare applications.

# Acknowledgments

This work was supported in part by National Science Foundation grant IIS-1231742 and the National Institutes of Health grant R21CA175974.

# Bibliography

+   [1] Edwin Rietveld, Hendrik C.C. de Jonge, Johan J. Polder, Yvonne Vergouwe, Henk J. Veeze, Henriëtte A. Moll, and Ewout W. Steyerberg. Anticipated costs of hospitalization for respiratory syncytial virus infection in young children at risk. The Pediatric Infectious Disease Journal, 23(6):523–529, 2004.
+   
+   [2] Michael A. Cucciare and William O'Donohue. Predicting future healthcare costs: how well does risk-adjustment work? Journal of Health Organization and Management, 20(2):150–162, 2006.