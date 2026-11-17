
This page intentionally left blank

## Chapter 6

## GROUP METHOD OF DATA HANDLING USING DISCRETE DIFFERENTIAL EVOLUTION IN MATLAB

Donald Davendra, Godfrey Onwubolu and Ivan Zelinka

## ABSTRACT

This chapter describes the application of Group Method of Data Handling (GMDH) using Discrete Differential Evolution (DDE). DDE is a discrete variant of the Differential Evolution algorithm, designed to be used in the integer problem space. This makes it an ideal optimizer for the generic GMDH framework. The code is written in the Matlab software and detailed code description is provided with pseudocode representation given in the chapter for all the major functions.

## 1. GROUP METHOD FOR DATA HANDLING

The framework for modeling chosen for this applied research is based on the Group Method for Data Handling (GMDH) introduced by Ivakhnenko (details are found in [2-4]) as a mean of identifying nonlinear relations between input and output variables. The multi-layered iteration (MIA) network is one of the variants of GMDH.

The MIA relationship between the inputs and the output of a multiple inputs single output self-organizing network can be represented by an infinite Volterra-Kolmogorov-Gabor (VKG) polynomial of the form [2-4]:

\( y_n = a_0 + \sum_{i=1}^M a_i x_i + \sum_{i=1}^M \sum_{j=1}^M a_{ij} x_i x_j + \sum_{i=1}^M \sum_{j=1}^M \sum_{k=1}^M a_{ijk} x_i x_j x_k \cdots, \quad (1.1) \)

where \( X = (x_1, x_2, \dots, x_M) \) is the vector of input variables and \( A = (a_0, a_i, a_{ij}, a_{ijk} \dots) \) is the vector of coefficients or weights.

When the GMDH network is completed, there is a set of original inputs that filtered through the layers to the optimal output node. This is the computational network that is to be used in computing predictions (in our application, classifications are implied). The best nodes in the input layer (starred nodes in Fig. 1.1) are retained and form the input to the next layer. The inputs for layer 1 are formed by taking all combinations of the surviving output approximations from the input layer nodes. It is seen that at each layer the order of the polynomial approximation is increased by two. The layer 2 best nodes for approximating the system output are retained and form the

![](img/daa8dcd2f00ff4b3696b74df18c75074_250_0.png)

Fig. 1.1. GMDH Network.

layer 3 inputs. This process is repeated until the current layer's best approximation is inferior to the previous layer's best approximation.

### 1.1. Advantages of the Basic GMDH Technique

The advantage of using pairs of input is that only six weights (coefficients) have to be computed for each neuron(s). The number of neuron(s) in each layer increases approximately as the square of the number of inputs. During each training cycle, the synaptic weights of each neuron(s) that minimize the error norm between predicted and measured values are computed and those branches that contribute least to the output of the neuron(s) are discarded, the remaining branches being retained and their synaptic weights kept unchanged thereafter. A new layer is subsequently added and the procedure is repeated until the specified termination conditions are met.

There could be summarized that the GMDH-type polynomial networks influence the contemporary artificial neural network algorithms with several other advantages [4]:

- (1) they offer adaptive network representations that can be tailored to the given task;
- (2) they learn the weights rapidly in a single step by standard ordinary least square (OLS) fitting which eliminates the need to search for their values, and which guarantees finding locally good weights due to the reliability of the fitting technique;
- (3) these polynomial networks feature sparse connectivity which means that the best discovered networks can be trained fast.

### 1.2. Limitations of GMDH Technique

Although standard GMDH provides for a systematic procedure of system modeling and prediction, it has also a number of shortcomings. Anastasakis and Mort [1] have carried out a comprehensive study of the shortcomings of GMDH:

### Selection of Input Arguments:

One of the main features of GMDH is its ability to objectively select the most appropriate input arguments amongst a set of candidates. However, the identification of these candidate input arguments is not straightforward and may affect its performance.

### Inaccuracies in Parameter Estimation

The method of least squares estimates is the most popular method to calculate the coefficients of partial descriptions. If the data matrix is well defined its estimates will be accurate however, in the majority of real world systems the data matrix is ill-defined and the least squares biased.

### Multicollinearity

Another problem found exclusively in multi-layer algorithm, which affects the stability of coefficients, is that of multicollinearity.

### Reduction of Complexity

Another shortcoming that found GMDH approach is a tendency to generate quite complex polynomial (since the complexity of the network increases with each training and selection cycle through addition of new layers) for relatively simple systems (data input); also, an inclination to producing overly complex network (model) when dealing with highly nonlinear systems owing to its limited generic structure (quadratic two-variable polynomial).

### Formulas of Partial Descriptions

Despite the wide range of partial descriptions majority of researchers follow the argument that Volterra series are capable of identifying any nonlinear system and therefore have adopted polynomial partial descriptions similar to Ivakhnenko polynomial. However, due to the complexity of the model and the requirement of including the theory behind the object, many modifications have been designed in order to adapt to system's properties.

### Over-fitting

A consequence of complexity is the over-fitting problem and poor generalization. Partition of Data: The objectivity of GMDH algorithm is based on the utilization of an external criterion to select the optimum model, which requires the partition of the data.

### Low Accuracy in GMDH Method

In many cases and particularly in applications of long range prediction the GMDH has been observed to be inaccurate.

## 2. DIFFERENTIAL EVOLUTION SCHEMA

The differential evolution (DE) algorithm introduced by Storn and Price [10] is a novel parallel direct search method, which utilizes Np parameter vectors as a population for each generation G. DE is one of the extant evolutionary approaches used to solve complex real-life problems. It was primarily designed for continuous domain space formulation, but was reformulated to solve permutative problems by [5]. DE has a specialized nomenclature that describes the adopted configuration. This takes the form of DE/x/y/z, where x represents the solution to be perturbed (such a random or best). The y signifies the number of difference vectors used in the perturbation of x, where a difference vector is the difference between two randomly selected although distinct members of the population. Finally, z signifies the recombination operator performed such as bin for binomial and exp for exponential. Algorithm 2.1 provides a pseudocode listing of the

### Algorithm 2.1 Pseudocode for classical Differential Evolution

Precondition:
Population_size, Problem_size, Weighting_factor(F), Crossover_rate(CR).

```
function DE()
Population ← InitializePopulation(Population_size, Problem_size)
EvaluatePopulation(Population)
S_best ← GetBestSolution(Population)
while ¬ StopCondition() do
   NewPopulation ← ∅
   for P_i ∈ Population do
      S_i ← NewSample(P_i, population, Problem_size, F, CR)
      if Cost(S_i) < Cost(P_i) then
         NewPopulation ← S_i
      else
         NewPopulation ← P_i
   Population ← NewPopulation
   EvaluatePopulation(Population)
   S_best ← GetBestSolution(Population)
return S_best
```

DE algorithm [(6, 7, 9, 10)] for optimizing a cost function, specifically a DE/rand/1/bin configuration.

The overall steps involved in the classical DE are summarized here:

- Step 1: Initialization,
- Step 2: Mutation,
- Step 3: Crossover,
- Step 4: Selection,
- Step 5: Stopping criteria.

## 3. DISCRETE DIFFERENTIAL EVOLUTION

The discrete version of differential evolution (DDE) is an integer based approach formulated around the Backward/Forward transformation approach of [6]. The basic outline can be given as follows:

- Initial Phase

- Population Generation: a sequence of discrete values is generated within a predefined range, where replication is allowed.

- Conversion

- Forward transformation: this conversion schema transforms the discrete individual into the required continuous individual

\( x' = -1 + \frac{x \cdot f \cdot 5}{10^3 - 1} \).

- DE Strategy: the specified DE strategy is applied to the continuous individual to create the trial individual.

- Backward Transformation: this conversion schema transforms the continuous trial individual back into a discrete individual

\( x = \frac{(1 + x') \cdot (10^3 - 1)}{5 \cdot f} \).

- Repairment: any value which is outside of the given bound is regenerated within the bounds.

The initial phase simply generates a discrete population where each element in the individual is generated within a specified bound.
