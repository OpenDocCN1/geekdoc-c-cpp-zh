nonlinear relationships between input and output variables. The multilayered iteration (MIA) network is one of the variants of GMDH. The MIA relationship between the inputs and the output of a multiple inputs single output self-organizing network can be represented by an infinite Volterra-Kolmogorov-Gabor (VKG) polynomial of the form [1]:

$$y_n = a_0 + \sum_{i=1}^M a_i x_i + \sum_{i=1}^M \sum_{j=1}^M a_{ij} x_i x_j + \sum_{i=1}^M \sum_{j=1}^M \sum_{k=1}^M a_{ijk} x_i x_j x_k \dots, \quad (2.1)$$

where $X = (x_1, x_2, \dots, x_M)$ is the vector of input variables and $A = (a_0, a_i, a_{ij}, a_{ijk} \dots)$ is the vector of coefficients or weights. The formulation of the GMDH framework here follows that of [6].

# 2.1.1. GMDH layers

When constructing a GMDH network, all combinations of the inputs are generated and sent into to the first layer of the network. The outputs from this layer are then classified and selected for input into the next layer with all combinations of the selected outputs being sent into layer 2. This process is continued as long as each subsequent layer$_{(n+1)}$ produces a better result than layer$_{(n)}$. When layer$_{(n+1)}$ is found to not be as good as the layer$_{(n)}$, the process is stopped.

# 2.1.2. GMDH nodes

Self-organizing networks are constructed from elemental polynomial neurons each of which possesses only a pair of dissimilar inputs $(x_i, x_j)$. Each layer consists of nodes generated to take a specific pair of the combination of inputs as its source. Each node produces a set of coefficients $a_i$ where $i \in \{0, 1, 2 \dots m\}$ such that Eq. (2.2) is estimated using the set of training data. This equation is tested for fit by determining the mean square error of the predicted $\hat{y}$ and