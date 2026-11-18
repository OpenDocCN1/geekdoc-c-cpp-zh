
powerful learning algorithms used in the neural network, which adjusts the value of each neuron by back-propagating the gradient value of output error to minimize the error function. However, the BP algorithm may trap at a local optimal solution due to its physical property and may not find a global optimal solution out effectively.

In order to prevail over this problem, numerous approaches have introduced in the literatures [5]–[10] aiming to provide effective and efficient methods to find global optimums. In comparison with different types of optimizing methods, evolutionary algorithms (EAs) are developed by imitating evolutionary mechanism and biological behavior to search global optimums. EAs do not require or use any gradient information in the supervised learning, and that information is unavailable to obtain in certain applications. On the other hand, the EAs utilize only the message from relative individuals as unsupervised learning, and possess different mutative mechanism to prevent trapping at local optimums. Therefore, in [6]–[10], different protocols of evolution algorithms, including Genetic Algorithm (GA), Particle Swarm Optimization (PSO) and Differential Evolution (DE), have been utilized for training parameters of feed-forward neural networks. Moreover, in [11], [12], Karaboga and Basturk have proposed a novel swarm intelligence algorithm, named Artificial Bee Colony (ABC) algorithm, based on imitating foraging behavior of natural bees for numerical optimization problems, and their work has been proved to outperform other metaheuristic approaches, including GA, PSO and DE, on different constraint problems.

In this paper, we propose a Takagi-Sugeno-Kang-type (TSK-type) NFS with ABC algorithm to obtain optimal parameters, named NFS_ABC, for dealing with complex nonlinear system problems. The proposed NFS_ABC is composed of two parts, including structure learning and parameter learning. In the structure learning phase, an adaptive clustering method for partitioning input variables is exploited to build fuzzy rules and the linguistic term of first-order TSK-type is conducted to be the consequent clause of each fuzzy rule. In the parameter training phase, the ABC algorithm is applied for parameter optimization, and all free parameters will be updated by batch learning.

## 2 Structure of Neuro-Fuzzy Systems

In this section, we introduce the structure of NFS_ABC constructed by adaptive clustering algorithm and TSK-type fuzzy reasoning, which is shown as Fig. 1. The premise part of the NFS_ABC utilizes distinct fuzzy sets to partition fuzzy rules, and the NFS_ABC exploits the first-order TSK-type reasoning to be the consequence of each fuzzy IF-THEN rule. The NFS_ABC is composed of five layers. The mathematical functions of each layer in the NFS_ABC are explicitly described as follows. In the following description, $u_j^{(l)}$ denotes the output of a node in the $l$-th layer.

Layer 1 (Input Layer) - No computation is done in layer 1. Each node in this layer, which corresponds to one input variable, only transmits input values to the next layer directly.

$u_i^{(1)} = x_i$

Layer 2 (Fuzzification Layer) - Each node in this layer calculates the output from layer 1 into a fuzzy set as fuzzification layer.

$u_{ij}^{(2)} = \exp(- \frac{(u_i^{(1)} - m_{ij})^2}{\sigma_{ij}^2})$

where $m_{ij}$ and $\sigma_{ij}^2$ are the mean and variance of the Gaussian membership function, respectively, of the $j_{th}$ term of the $i_{th}$ input variable $x_i$.

Layer 3 (Rule Layer) - The fuzzy AND operator is adopted to perform the precondition part of fuzzy rules. As a result, the output function of each rule node can be denoted by

$u_j^{(3)} = \phi_j = \prod_i (u_{ij}^{(2)})$

where the $\prod_i u_{ij}^{(2)}$ of a rule node represents the firing strength of its corresponding rule.

![](img/207b1156b3e1975e9436d1783250becc_174_0.png)

Fig. 1. Structure of the neuro-fuzzy system constructed by adaptive clustering algorithm and TSK-type fuzzy reasoning.

Layer 4 (Consequent Layer) - Nodes in layer 4 are called the consequent nodes. The function of consequent nodes forms the combination of input variables $\bar{X} = (x_1 ... x_n)$.

$$u_j^{(4)} = \sum_{i=1}^n a_{ij} x_i(t)$$ (4)

Layer 5 (Output Layer) - The output node in layer 5 integrates all of the actions from layers 4 and acts as a fuzzy defuzzification with

$$y = u^{(5)} = \frac{\sum_{j=1}^R \phi_j \left( \sum_{i=1}^n a_{ij} x_i \right)}{\sum_{j=1}^R \phi_j}$$ (5)

where R is the total number of fuzzy rules and y is the output of the model of NFS_ABC.

In the first generation, all the input samples would be transmitted to the NFS_ABC to determine the structure and the initial weights in the NFS_ABC. After generating proper architecture based on the adaptive clustering algorithm in the structure learning phase, the number of fuzzy rules will be fixed in the consequent generations. In other words, the architecture of NFS_ABC will not be changed in the parameter learning phase, and all the free parameters would be adjusted in the parameter learning phase.

## 3 Parameter Optimizing in the NFS_ABC

Karaboga in 2005 [13] proposed the Artificial Bee Colony (ABC) algorithm for optimizing numerical problems. The algorithm simulates the intelligent foraging behavior of natural bee swarms. The general scheme of the ABC algorithm is illustrated in Fig. 2. The main steps of the ABC algorithm are given below:

- Initialize population
- REPEAT
  - (a) Employed bees search better food sources according to previous memory.
  - (b) Onlooker bees search optimal position of food sources depending on dances of employed bees.
  - (c) Scout bees search new area for discovering potential food sources.
- UNTIL (terminated condition)

In the ABC algorithm, three different types of artificial bees are used in the colony, including employed bees, onlookers and scouts. Employed bees search the probable food sources memorized previously to find a local optimal solution; onlooker bees

![](img/207b1156b3e1975e9436d1783250becc_176_0.png)

Fig. 2. Flowchart of ABC algorithm, where Gen here is the generation counter.

wait on the dance area initially for making decision to choose better food sources according to the evaluated information made by employed bees. Finally, when the food sources are exhausted, the scout bees will look for new food sources by random search. In the ABC algorithm, the first half of artificial bees contains employed bees and the remaining constitutes onlooker bees. In the training manner of ABC algorithm, the role of scout bees aims to explore a new source randomly, but a large number of scouts would lead to heavily computational load in terms of random search. For each existing food source, only one employed bee will be applied to discover a local optimal solution.

At the first step, initial population of SN solutions (food sources), [x1 ... xSN], was generated randomly, where SN was denoted as the size of population. Each solution (food source) is a D-dimensional vector, where D denoted as the number of the updated parameters. Employed or onlooker bees search modified sources based on the previous position of food source in their memory and evaluate the nectar qualities (fitness values) of the new sources. A candidate food source was made based on a comparison process of food source positions, which is described as

$v_{ij} = x_{ij} + \phi_{ij}(x_{ij} - x_{kj})$ (6)

where j ∈ [1, 2 .. D] is a randomly chosen index and, k is also determined randomly but should be different from i. \(\phi_{ij}\) is a scaling factor lies in the range [-1,1] to determine the distance between the original food and the candidate food.

If the quality of candidate food is better than the old one in her memory, then the old one will be replaced with the candidate; otherwise, the old one will be preserved. In other words, a pocket selection is exploited in the sifting process.

After all employed bees have done the local search operation, onlooker bees evaluate the nectar information provided by employed bees to choose better position of food sources with regard to the presence of probability of nectar qualities (fitness values). The probability of nectar qualities is generated by the following expression.

$$p_i = \frac{fit_i}{\sum_{k=1}^{SN} fit_k} \tag{7}$$

The scout bees evaluate each food in the final step of each generation. If a food source cannot be modified further, then it will be abandoned and replaced with a new food source by the scout bees.

## 4 Simulation Results

In order to verify the effectiveness and feasibility of the NFS_ABC, we engage two function approximation problems, including Identification of the Dynamic System and Chaotic Series Prediction, in this section. In an attempt to show the remarkable results of NFS_ABC, the comparative NFSS with different kinds of evolution algorithms involving GA, PSO and DE are adopted in this paper. Therefore, they are represented as NFS_GA, NFS_PSO and NFS_DE. For a meaningful comparison, we use the same population size and number of generations, which are set to 50 and 2000, respectively, in each comparative model. In this simulation, the total number of evaluations is 2000 × 50 = 100,000 for every single run. For each testing example, there are ten times statistical analysis to investigation.

### 4.1 Example 1 - System Identification

The NFSs are applied to the identification of the dynamic system, where the data set is generated by the following equation.

$$y(t+1) = \frac{y(t)}{y^2(t)+1} + u^3(t) \tag{8}$$

where u(t) is the control input with u(t) ∈ [-1,1], and y(t) is the system output with -2 ≤ y(t) ≤ 2 and y(0) = 0. The [input; output] data format is [u(t), y(t); y(t+1)]. The training signal is generated by
