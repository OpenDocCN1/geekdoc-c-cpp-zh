# # GMDH-Based Modified Polynomial Neural Network Algorithm

Alexander Tyryshkin, Anatoliy Andrakhanov and Andrey Orlov

# ## 6.1 Modified Polynomial Neural Network

The polynomial neural network (PNN) represents a multilayer structure made of neurons (partial descriptions), comprised of the polynomial functions from one or more arguments. Classical algorithm of GMDH-type PNN construction is multilayer iterative algorithm [1] (MIA, according to its author), also known as PNN algorithm in English-language publications.

Nowadays there are a lot of modifications for multilayer GMDH algorithms available. Some of these modifications are included in the hierarchy of iterative GMDH algorithms (HIA) developed and discussed by Stepashko and Bulgakova (2013) [2]. “Modification” is, however, interpreted by most authors to mean their own change in the classical PNN construction algorithm (in network structure, neuron parameters etc.), when it is compared to the classical implementation. Sometimes this leads to confusion of the name for the algorithm considered in the chapter. In particular, a modification of the classical PNN algorithm is named the “modified PNN” in Madala and Ivakhnenko (1994) [3], while at the same time it is known as “relaxation iterative algorithm” (RIA) in HIA [2]. Table 6.1 provides an analytical review of the best known modifications offered. For completeness, the classical PNN algorithm is also provided in Table 6.1.

The mentioned modified PNNs have been successfully applied to the solution of different problems, such as: non-linear systems identification [4], predictive model of the plasma-etching process construction [5], modeling of the gas furnace process [6], modeling of the pH-neutralization