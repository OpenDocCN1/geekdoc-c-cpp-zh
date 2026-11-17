# 1.9. Limitations of GMDH Technique

Although standard GMDH provides for a systematic procedure of system modeling and prediction, it has also a number of shortcomings. Anastasakis and Mort [13] have carried out a comprehensive study of the shortcomings of GMDH:

Selection of Input Arguments: One of the main features of GMDH is its ability to objectively select the most appropriate input arguments amongst a set of candidates. However, the identification of these candidate input arguments is not straightforward and may affect its performance.

Inaccuracies in Parameter Estimation: The method of least square estimates is the most popular method to calculate the coefficients of partial descriptions. If the data matrix is well defined its estimates will be accurate however, in the majority of real world systems the data matrix is ill-defined and the least squares biased.

Multicollinearity. Another problem found exclusively in multilayer algorithm, which affects the stability of coefficients, is that of multicollinearity.

Reduction of Complexity: Another shortcoming found GMDH approach is a tendency to generate quite complex polynomial (since the complexity of the network increases with each training and selection cycle through addition of new layers) for relatively simple systems (data input); also, an inclination to producing overly complex network (model) when dealing with highly nonlinear systems owing to its limited generic structure (quadratic two-variable polynomial).

Formulas of Partial Descriptions: Despite the wide range of partial descriptions majority of researchers follow the argument that Volterra series are capable of identifying any nonlinear system and therefore have adopted polynomial partial descriptions similar to Ivakhnenko polynomial. However, due to the complexity of the model and the requirement of including the theory behind the object, many